# Crypto Platform Docs

> 加密货币平台架构文档：交易所 + 支付网关 + 托管钱包，三个独立可部署的 Go 服务。
> 面向想学习加密货币系统设计、或搭建自己交易平台的开发者。

## 系统总览

```
                    ┌─────────────────────────────────┐
                    │       Custody Service           │
                    │     （唯一接触私钥的服务）          │
                    │                                 │
                    │  地址池(AES加密)  TRC20扫描器     │
                    │  提现签名+广播     冷钱包+归集     │
                    │  大额审批流       Webhook队列     │
                    │  监控告警        React管理后台    │
                    └──────────────┬──────────────────┘
                                   │ HMAC-SHA256
              ┌────────────────────┴────────────────────┐
              ▼                                         ▼
    ┌──────────────────┐                    ┌──────────────────┐
    │     Exchange     │                    │      Payfin      │
    │   加密货币交易所  │                    │    USDT支付网关   │
    │                  │                    │                  │
    │ 撮合引擎(Actor)   │                    │ 支付订单/结算      │
    │ 现货/合约交易      │                    │ 商户系统/回调      │
    │ 用户/钱包/后台    │                    │ H5收银台         │
    └──────────────────┘                    └──────────────────┘
```

**协作关系：** Exchange 和 Payfin 的链上能力（充值地址、链上扫描、提现广播）全部由 Custody 提供，通过 HMAC 签名 API 调用 + Webhook 回调解耦。三个服务独立部署，可单独使用或组合。

## 文档导航

| 文档 | 内容 |
|------|------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | **从这里开始** — 三服务架构总览（数据流/设计决策/API 契约/安全清单） |
| [EXCHANGE-FEATURES.md](EXCHANGE-FEATURES.md) | Exchange 功能列表（账户/钱包/撮合/合约/行情/扩展模块） |
| [CUSTODY-FEATURES.md](CUSTODY-FEATURES.md) | Custody 功能列表（钱包/状态机/风控/Webhook/监控/管理 API） |
| [PAYFIN-FEATURES.md](PAYFIN-FEATURES.md) | Payfin 功能列表（商户/订单/H5/入账/回调/结算/后台） |
| [PAYFIN-ARCHITECTURE.md](PAYFIN-ARCHITECTURE.md) | Payfin 技术架构（分层/数据模型/核心流程/认证体系） |
| [TECH-STACK.md](TECH-STACK.md) | 通用后端技术基础（Go/Gin/GORM/decimal/Redis/部署模式） |
| [EXCHANGE-TECH.md](EXCHANGE-TECH.md) | Exchange 特有技术（Actor 撮合/异步下单/JWT/WebSocket） |
| [CUSTODY-TECH.md](CUSTODY-TECH.md) | Custody 特有技术（密码学/TRON 签名/扫描器/风控） |

## 推荐阅读顺序

```
新手（了解全貌）:  ARCHITECTURE.md → EXCHANGE-FEATURES.md → CUSTODY-FEATURES.md
学习 Go 后端:      TECH-STACK.md → EXCHANGE-TECH.md → CUSTODY-TECH.md
深入研究撮合:      EXCHANGE-TECH.md §一（Actor 模型）
深入研究密码学:    CUSTODY-TECH.md §一（密钥/签名/加密）
搭建支付系统:      PAYFIN-FEATURES.md → PAYFIN-ARCHITECTURE.md
```

## 技术栈速览

| 层 | 技术 |
|----|------|
| 后端 | Go 1.22+ / Gin / GORM / PostgreSQL 16 / Redis 7 |
| 金额 | shopspring/decimal（DECIMAL(40,18)，禁止 float64） |
| 撮合 | Actor 模型（每交易对一 goroutine，无锁串行） |
| 密码学 | secp256k1 / AES-256-GCM / HMAC-SHA256 |
| 前端 | React 19 / Vite / Ant Design 5 |
| 部署 | Docker Compose，多阶段构建，非 root 运行 |

## Roadmap

- [ ] EVM 链（Ethereum/BSC/Polygon）扫描器接入
- [ ] 测试网真实链上闭环验证
- [ ] 冷钱包离线签名工具
- [ ] 自动归集定时任务

## License

MIT — 文档可自由引用、分发、修改，详见 [LICENSE](LICENSE)。
