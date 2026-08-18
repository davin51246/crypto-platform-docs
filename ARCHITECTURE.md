# Custody Service 架构总览

> 交易所 + 支付网关 + 托管钱包的三服务协作架构。**从这里开始阅读。**

## 一、三服务职责边界

```
┌─────────────────────────────────────────────────────────────────┐
│                        Custody Service                          │
│                    （唯一接触私钥的服务）                          │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ 地址池    │  │ TRC20    │  │ 提现签名      │  │ 冷钱包登记   │ │
│  │ 私钥AES  │  │ 扫描器    │  │ +广播+确认    │  │ +热→冷归集   │ │
│  └──────────┘  └──────────┘  └──────────────┘  └─────────────┘ │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ HMAC API  /v1/addresses, /v1/withdrawals, /v1/deposits   │   │
│  │ Webhook   deposit/withdrawal 事件推送（HMAC 签名）         │   │
│  │ Admin API /admin/* (X-Admin-Token) + React 管理后台       │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HMAC-SHA256 签名 HTTP
          ┌────────────────┴────────────────┐
          ▼                                 ▼
┌──────────────────────┐        ┌──────────────────────┐
│      Exchange        │        │       Payfin         │
│   （用户交易所）       │        │  （商户支付网关）      │
│                      │        │                      │
│ 用户账本 user_balances│        │ 商户账本 merchant_    │
│ 撮合引擎 (Actor)      │        │   balances           │
│ 现货/合约交易          │        │ 支付订单 PaymentOrder │
│                      │        │ Settlement 结算      │
│ 充值: webhook 入账    │        │ 充值: webhook →       │
│ 提现: 审批后提交       │        │  订单 paid + 商户通知  │
│  custody → webhook    │        │ 提现: settlement 审批 │
│  回写 completed       │        │  → custody → webhook  │
└──────────────────────┘        └──────────────────────┘
```

## 二、数据流

### 充值（链上 → 用户/商户账本）

```
用户链上转账
  → custody Scanner 轮询 TronGrid 发现 TRC20 transfer
  → 匹配地址池地址（addresses 表）
  → 确认数 ≥ 12 → deposits.confirmed
  → Webhook 推送（HMAC 签名）→ Exchange/Payfin
  → 各自入账：
      Exchange: deposit_records → user_balances + transaction_logs
      Payfin:   deposit_records → merchant_balances + 订单 paid + FeeRecord + 商户 webhook
```

### 提现（账本 → 链上）

```
Exchange: 用户提现 → 冻结余额 → 管理员审批 → custody /v1/withdrawals
Payfin:   商户 settlement → 扣余额 → 管理员审批 → custody /v1/withdrawals
                                              │
                              custody: pending →（大额则 pending_approval 审批）
                              → 本地签名（secp256k1）
                              → broadcast（TronGrid）
                              → 12 确认 → confirmed
                                              │
                            Webhook 回写 → completed + tx_hash
```

## 三、关键设计决策

| 决策 | 理由 |
|------|------|
| 独立 HTTP 服务而非共享库 | 私钥只存在一个最小化服务，攻击面可控；三个服务独立部署 |
| HMAC-SHA256 + nonce | 服务间认证，body+nonce+timestamp 签名，防重放 |
| 私钥 AES-256-GCM 入库 | 主密钥环境变量注入；API 响应永不含私钥 |
| 大额提现审批流 | approval_threshold 以上 → pending_approval → 管理员 approve/reject |
| Webhook 持久化队列 | 先落库再投递，指数退避（2s→256s），最多 8 次，重启不丢 |
| external_ref 映射 | Exchange: u{id}:c{id} / wd:{id}；Payfin: order:{m}:{id} / st:{id} |
| 内网部署 | 监听 127.0.0.1，不打公网端口 |

## 四、目录结构

```
repos/
├── custody-service/          # 托管钱包（module: custody）
│   ├── cmd/server/           # 单进程：API + scanner + withdraw executor + monitor
│   ├── internal/
│   │   ├── middleware/       # hmac.go (客户端认证) + admin_auth.go (管理token)
│   │   ├── service/
│   │   │   ├── address/      # 地址池生成/分配/余额
│   │   │   ├── deposit/      # 充值记录/确认/webhook触发
│   │   │   ├── withdraw/     # 提现审批流/签名广播/归集
│   │   │   ├── client/       # 业务方管理 + webhook队列
│   │   │   └── monitor/      # 告警（余额低/扫描卡住）
│   │   ├── scanner/          # TRC20 扫描器
│   │   └── pkg/
│   │       ├── tron/         # 签名/广播/BalanceOf/地址编解码
│   │       ├── hdwallet/     # secp256k1 密钥对
│   │       └── crypto/       # AES-256-GCM
│   └── admin-web/            # React 管理后台（9页面）
│
├── exchange/                 # 交易所（module: exchange）
│   └── code/internal/
│       ├── custody/          # HMAC 客户端
│       ├── service/custody/  # webhook 应用器
│       ├── handler/custody/  # webhook 接收
│       └── engine/           # 撮合引擎（Actor 模型，与 custody 无关）
│
└── payfin/                   # 支付网关（module: paygate）
    └── internal/
        ├── custody/          # HMAC 客户端（同 Exchange 模式）
        ├── service/custody/  # webhook 应用器
        └── handler/custody/  # webhook 接收
```

## 五、API 契约

### Custody 业务 API（HMAC 认证）

| 方法 | 路径 | 用途 |
|------|------|------|
| POST | `/v1/addresses` | 分配充值地址（幂等 per external_ref） |
| POST | `/v1/withdrawals` | 提现申请（返回 withdrawal_id + 初始状态） |
| GET | `/v1/withdrawals/:id` | 状态查询 |

### Custody Webhook（→ 业务方）

| Event | 载荷 | 触发 |
|-------|------|------|
| `deposit` | external_ref, coin, amount, tx_hash, address | 充值确认 |
| `withdrawal` | external_ref, status, tx_hash, error | 提现状态变更 |

### 业务方 Webhook 接收

| 项目 | 路径 |
|------|------|
| Exchange | `POST /api/v1/custody/webhook` |
| Payfin | `POST /api/v1/custody/webhook` |

## 六、安全清单

- [x] 私钥 AES-256-GCM 加密，主密钥环境变量
- [x] 私钥永不出 API
- [x] HMAC-SHA256 + nonce 防重放
- [x] Admin X-Admin-Token 认证
- [x] 大额提现人工审批
- [x] 黑名单/频次/冷却风控
- [x] 内网部署（127.0.0.1 绑定）
- [x] Webhook 队列化重试

## 七、Roadmap

- [ ] Exchange/Payfin 生产部署联调（本地已验证）
- [ ] Nile 测试网充 TRX 激活地址 → 真实链上闭环
- [ ] 冷钱包离线签名工具
- [ ] 自动归集定时任务
- [ ] 主网切换
