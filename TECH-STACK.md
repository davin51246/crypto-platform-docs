# 技术框架 — 通用后端基础（三项目共用）

> 本文档是三个项目共用的 Go 后端技术栈。各项目特有技术见：
> - [EXCHANGE-TECH.md](EXCHANGE-TECH.md) — Exchange 特有（JWT/WebSocket/Actor 撮合/React Web）
> - [CUSTODY-TECH.md](CUSTODY-TECH.md) — Custody 特有（密码学/TRON 签名/Webhook 队列）

## 一、Go 1.22+

| 项目 | 使用点 |
|------|--------|
| 三个项目 | 全部后端 |

**本项目用到的 Go 特性：**
- **goroutine + channel** — 撮合引擎 Actor、扫描器、提现执行器、webhook worker
- **context.Context** — 全链路超时/取消传递
- **interface 小接口** — Broadcaster、CallbackNotifier（1-2 方法）
- **错误包装** — `fmt.Errorf("context: %w", err)` 保留错误链
- **select 多路复用** — `select { case ch <- msg: case <-ctx.Done(): }` 优雅退出

## 二、Gin — Web 框架

| 位置 | 用法 |
|------|------|
| 路由 | `router.go` 分组：公开 / HMAC认证 / admin |
| 中间件 | CORS、RateLimit、Auth、Logger 链式挂载 |
| 绑定 | `c.ShouldBindJSON` 请求参数校验 |

**学习点：** 中间件链模型（请求 → CORS → 限流 → 认证 → handler → 响应）、路由分组、`c.Abort()` 短路。

## 三、GORM — ORM

| 位置 | 用法 |
|------|------|
| Model | `gorm:"primaryKey"` / `uniqueIndex` / `type:decimal(40,18)"` tag |
| 事务 | `db.Transaction(func(tx) {...})` 提现/入账 |
| 乐观锁 | `WHERE version = ?` + `RowsAffected == 0` 重试 |
| 行锁 | `FOR UPDATE SKIP LOCKED`（custody 地址分配） |
| 原子增减 | `gorm.Expr("available + ?", delta)` |

**学习点：** 金额精度（decimal 而非 float）、乐观锁防并发超扣、`INSERT ON CONFLICT DO NOTHING` 幂等。

## 四、shopspring/decimal — 金额

```go
amount := decimal.NewFromString("100.50")
total := amount.Mul(decimal.NewFromInt(100))
```
**铁律：金额禁止 float64。** 数据库 DECIMAL(40,18)，API 传输字符串。

## 五、Redis — 缓存/队列

| 用途 | Key 模式 |
|------|---------|
| Nonce 防重放 | `custody:nonce:{nonce}` SetNX 5min |
| JWT 黑名单 | `jwt:blacklist` |
| 限流 | `ratelimit:{ip}:{window}` |
| 行情缓存 | `ticker:{symbol}` 5s TTL |

## 六、Zap — 结构化日志

```go
logger.Info("withdrawal broadcast",
    zap.Uint64("id", w.ID),
    zap.String("txid", txID))
```
JSON 格式输出，生产可接 ELK/Loki。开发 `NewDevelopment()`，生产 `NewProduction()`。

## 七、Viper — 配置

```yaml
password: "${DB_PASSWORD}"
```
- 环境变量覆盖（`AutomaticEnv` / custody 手动 expandEnv 支持 `${VAR:-default}`）
- 敏感配置（密钥/密码）只走环境变量，不提交 git

## 八、PostgreSQL 16 设计模式

| 设计 | 说明 |
|------|------|
| DECIMAL(40,18) | 金额，18 位小数够所有币种 |
| TIMESTAMPTZ | UTC 存储，前端转时区 |
| 乐观锁 version | 余额并发控制 |
| 唯一索引 | tx_hash / address / external_ref 幂等 |
| golang-migrate | 成对 up/down 迁移文件 |

**状态机设计（三项目通用模式）：**

```
充值:  pending → confirmed → credited
提现:  pending → (pending_approval) → signed → broadcast → confirmed
                                           ↘ rejected / failed(可重试)
地址:  idle → assigned → used
订单:  pending → confirming → paid → expired/cancelled
```

## 九、部署（Docker 通用模式）

| 服务 | 镜像 | 说明 |
|------|------|------|
| postgres | postgres:16-alpine | 独立容器 |
| redis | redis:7-alpine | requirepass |
| API | 多阶段构建 alpine | CGO_ENABLED=0 静态编译，非 root 运行 |

**安全部署模式：**
```
公网 → nginx(443 SSL) → 业务 API
内网: custody 只被业务服务调用
数据库/Redis: 仅 Docker 网络，iptables 封公网
```

## 十、选型决策记录（跨项目）

| 决策 | 理由 |
|------|------|
| 独立 custody 服务（非共享库） | 私钥隔离，三个服务独立部署 |
| HMAC 服务间认证（非 OAuth） | 简单可靠，无 token 过期管理 |
| Webhook 队列化（非同步调用） | 重启不丢，指数退避 |
| 乐观锁（非悲观锁） | 冲突少场景性能好，冲突重试 |
| 内网绑定 + iptables（非应用层白名单） | 纵深防御，最外层拦截 |
| 客户端代码复制（非共享模块） | 三个服务独立部署，避免版本耦合 |
