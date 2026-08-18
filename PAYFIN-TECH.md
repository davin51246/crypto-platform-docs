# Payfin 特有技术

> Payfin（支付网关）特有的技术实现。通用 Go 后端基础见 [TECH-STACK.md](TECH-STACK.md)。

## 一、三服务架构中的定位

```
                    ┌─────────────────────────┐
                    │      custody-service    │
                    │  私钥 + 地址池 + 链上扫描 │
                    │  + 签名广播（唯一碰私钥） │
                    └───────────┬─────────────┘
                                │ HMAC API / Webhook
              ┌─────────────────┼─────────────────┐
              │                 │                 │
     ┌────────▼───────┐  ┌──────▼──────┐  ┌───────▼───────┐
     │   exchange     │  │   payfin    │  │     ...       │
     │ 用户账本+撮合   │  │ 商户账本+订单│  │               │
     └────────────────┘  └─────────────┘  └───────────────┘
```

| 职责 | custody | exchange | payfin |
|------|---------|----------|--------|
| 私钥/签名 | ✅ 唯一 | ❌ | ❌ |
| 链上扫描 | ✅ | ❌ | ❌ |
| 地址池 | ✅ | ❌ | ❌（经 custody API 分配） |
| 商户账本 | ❌ | ❌ | ✅ |
| 支付订单 | ❌ | ❌ | ✅ |
| 结算流程 | 出款执行 | — | 申请/审批/账本 |

## 二、进程与部署

```
payfin/
├── cmd/
│   ├── server/     # API 服务入口（端口 8080，单进程含 Web UI）
│   └── migrate/    # golang-migrate 数据库迁移
├── internal/
│   ├── config/     # Viper 配置 + ${ENV:-default} 展开
│   ├── model/      # GORM 实体与枚举
│   ├── handler/    # merchant / payment / admin / settlement / custody / web
│   ├── service/    # merchant / payment / callback / settlement / admin / custody
│   ├── repository/ # merchant / payment / balance / admin
│   ├── middleware/ # merchant(HMAC) / admin / session / ratelimit / logger
│   ├── pkg/        # crypto(AES) / hdwallet / errcode / response
│   ├── custody/    # custody-service HMAC 客户端
│   └── router/     # 路由注册 + 依赖注入
├── migrations/     # golang-migrate 迁移
├── templates/      # Go html/template 页面（H5 支付 + 管理/商户后台）
├── config/config.yaml
└── docker-compose.yml  # PostgreSQL + Redis + API
```

## 三、分层架构

```
Handler  →  Service  →  Repository  →  DB/Redis
   │           │
Middleware   Pkg (纯工具)
```

| 层 | 职责 | 关键约束 |
|----|------|---------|
| Handler | 参数绑定、调用 Service、返回统一 JSON | 不碰业务逻辑 |
| Service | 业务编排、事务、乐观锁重试、外部服务调用 | 不处理 HTTP |
| Repository | GORM CRUD、Redis 操作 | 无业务逻辑 |
| Model | 表结构映射、枚举类型 | decimal 金额、UTC 时间 |

## 四、核心流程

### 4.1 订单创建（地址经 custody 分配）

```
商户后端 ──HMAC──▶ POST /api/v1/payment/order/create
                        │
                        ├─ 币种查找（symbol 与 custody 对齐）
                        ├─ 幂等检查（merchant_order_id）
                        ├─ Custody.AllocateAddress(coin, "order:{mid}:{oid}")
                        │     └─ custody 幂等分配池内地址
                        ├─ 生成本地地址归属映射
                        ├─ 生成 payment_token（48 位随机 hex）
                        └─ 返回 payment_url = /pay/{token}
```

### 4.2 充值入账（custody webhook 驱动）

```
custody 扫描到账（12 确认）
        │
        ▼
POST /api/v1/custody/webhook   (HMAC-SHA256(body) 验签)
        │
        ▼
ApplyDeposit
  ├─ 地址找商户（精确匹配 → 忽略大小写回退）
  ├─ tx_hash 幂等检查
  ├─ 创建充值记录 (pending)
  └─ ProcessDeposit（事务 + 乐观锁）
       ├─ deposit → credited
       ├─ 商户余额入账
       ├─ 余额变动流水
       ├─ 手续费记账（商户费率）
       ├─ 匹配订单 → paid + tx_hash
       └─ NotifyPaymentSuccess → 商户 webhook（HMAC 签名 + 8 次重试）
```

### 4.3 结算出款（审批驱动 custody）

```
商户 ──HMAC──▶ POST /payment/settlement/apply
                    ├─ 余额校验
                    ├─ 乐观锁扣 available（冻结在结算单）
                    └─ settlement: pending
                        │
管理员 ──▶ POST /admin/settlements/:id/approve
                    ├─ 校验状态必须 pending
                    ├─ Custody.CreateWithdrawal(symbol, amount, to, "st:{id}")
                    ├─ 成功 → processing     ← 失败保持 pending 可重试
                    └─ 失败 → 返回错误，状态不变
                        │
custody 出款 webhook（signed/broadcast/confirmed/failed）
                    │
        ApplyWithdrawal
          ├─ 终态保护（completed/rejected 不可回退）
          ├─ confirmed → completed + tx_hash
          └─ failed → rejected + 备注
```

## 五、认证体系（三套并行）

| 通道 | 方式 | 用途 |
|------|------|------|
| 商户 API | HMAC-SHA256(body+nonce+ts) + Redis nonce | `/api/v1/` 商户接口 |
| 管理 API | X-Admin-Key 请求头 | `/api/v1/admin/` 管理接口 |
| Web 后台 | Redis Session Cookie | `/admin/*` `/merchant/*` 页面 |
| Custody 客户端 | HMAC-SHA256(body+nonce+ts) | 调用 custody API |
| Custody Webhook | HMAC-SHA256(body) 验签 | 接收 custody 通知 |
| H5 支付页 | 无认证（payment_token 能力令牌） | `/pay/:token` 公开 |

## 六、安全设计要点

| 要点 | 实现 |
|------|------|
| 金额精度 | shopspring/decimal，DB DECIMAL(40,18)，API 字符串传输 |
| 并发安全 | 余额乐观锁 version + 3 次重试；唯一索引幂等 |
| Secret 存储 | AES-256-GCM 可逆加密（HMAC 需要明文），主密钥 env 注入 |
| 防重放 | nonce Redis SetNX 5min + 时间戳窗口 ±5min |
| 防扫描 | payment_token 48 位随机 hex（枚举空间 2^192） |
| 状态机 | 结算终态保护，审批前置校验 |
| 双通道防重 | 链上扫描与 webhook 双通道幂等 |

## 七、与 Custody 的契约

| 调用 | 端点 | 签名 | 幂等键 |
|------|------|------|--------|
| 地址分配 | POST /v1/addresses | body+nonce+ts | external_ref |
| 提现提交 | POST /v1/withdrawals | body+nonce+ts | external_ref |
| 提现查询 | GET /v1/withdrawals/:id | nonce+ts | — |
| 充值通知 | ← POST /api/v1/custody/webhook | HMAC(body) | tx_hash |
| 出款通知 | ← 同上 | HMAC(body) | external_ref + 状态机 |

## 八、技术栈

| 组件 | 选型 |
|------|------|
| 语言 | Go 1.22+ |
| Web 框架 | Gin |
| ORM | GORM |
| 数据库 | PostgreSQL 16 |
| 缓存 | Redis 7（session/限流/nonce） |
| 配置 | Viper + 自定义 ${ENV:-default} 展开 |
| 日志 | Zap 结构化 JSON |
| 金额 | shopspring/decimal |
| 迁移 | golang-migrate |
| 前端 | Go html/template 服务端渲染（无 SPA 构建链） |
| 部署 | Docker 多阶段构建（alpine，非 root） |

## 九、Roadmap 与演进

| 项 | 状态 | 说明 |
|----|------|------|
| 本地链上扫描 | 已废弃 | scanner 进程和 hdwallet/地址池代码保留，由 custody 接管 |
| 多链 | TRON/BSC/ETH 全链路 | Polygon 配置就绪待接入 |
| 结算明细 API | 待实现 | 明细记录已建 |
| 前端框架 | Go template | 如复杂度上升可迁移 Vue 3 |
