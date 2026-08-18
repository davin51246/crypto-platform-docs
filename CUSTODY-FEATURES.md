# Custody Service 功能列表

> 独立托管钱包服务 — Go 1.22+ / Gin / GORM / PostgreSQL / Redis
> 供 Exchange 和 Payfin 通过 HMAC API 调用，私钥只存在于本服务

## 一、核心钱包能力

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 地址池管理 | ✅ | 批量预生成，idle/assigned/used 状态机 |
| 2 | 密钥对生成 | ✅ | secp256k1，TRON(T...)/ETH(0x...) 双格式 |
| 3 | 私钥加密存储 | ✅ | AES-256-GCM，主密钥环境变量注入 |
| 4 | 地址分配 API | ✅ | HMAC 认证，幂等 per external_ref |
| 5 | TRC20 充值扫描 | ✅ | TronGrid 轮询 + DB 游标断点续扫 |
| 6 | 确认数机制 | ✅ | 默认 12 确认，30s 复查循环 |
| 7 | 提现签名 | ✅ | triggerconstantcontract → 本地 secp256k1 签名 |
| 8 | 提现广播 | ✅ | SendRawTransaction via TronGrid |
| 9 | 链上确认追踪 | ✅ | 广播后轮询 12 确认 → confirmed |
| 10 | 余额查询 | ✅ | BalanceOf（TRC20） |
| 11 | 冷钱包登记 | ✅ | 仅存地址不存私钥 |
| 12 | 热→冷归集 | ✅ | 全额转账到冷钱包，复用签名广播链路 |
| 13 | 多链配置 | ✅ | TRON + Ethereum/BSC/Polygon 配置就绪（EVM 扫描待接入） |

## 二、提现状态机

```
pending → signed → broadcast → confirmed ✅
   │                     └──→ failed（可 retry）
   │
   └→ pending_approval（大额）→ approve → pending
                              └→ reject → rejected
```

| # | 功能 | 状态 |
|---|------|:---:|
| 1 | 大额审批流 | ✅ approval_threshold 以上强制人工审批 |
| 2 | 审批 API | ✅ approve/reject + 备注 |
| 3 | 失败重试 | ✅ admin retry 端点 |
| 4 | 状态推送 | ✅ webhook 全状态变更通知 |

## 三、风控与安全

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | HMAC-SHA256 认证 | ✅ body+nonce+timestamp 签名 |
| 2 | Nonce 防重放 | ✅ Redis SetNX，5 分钟窗口 |
| 3 | 时间戳窗口 | ✅ ±5 分钟 |
| 4 | Admin Token 认证 | ✅ X-Admin-Token，constant-time 比较 |
| 5 | 黑名单地址 | ✅ 提现目标地址拦截 |
| 6 | 日频次限制 | ✅ 每 client 24h 100 笔 |
| 7 | 提现冷却 | ✅ 同 external_ref 5 分钟 |
| 8 | 每日限额 | ✅ per client daily_limit |
| 9 | 幂等 | ✅ 同 external_ref 返回已有记录 |
| 10 | 私钥不出 API | ✅ 所有响应无敏感字段 |
| 11 | 内网绑定 | ✅ 生产模式 127.0.0.1 |

## 四、Webhook 通知

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 充值到账推送 | ✅ event=deposit（金额/哈希/地址） |
| 2 | 提现状态推送 | ✅ event=withdrawal（状态/哈希/错误） |
| 3 | 签名验证 | ✅ 业务方用 api_secret 验签 |
| 4 | 持久化队列 | ✅ webhook_logs 落库，重启不丢 |
| 5 | 指数退避重试 | ✅ 2s→256s，最多 8 次 |
| 6 | 重发 worker | ✅ 每 30s 扫到期记录 |

## 五、监控告警

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 热钱包余额低 | ✅ 低于 min_withdraw×10 告警 |
| 2 | 扫描卡住检测 | ✅ 游标 5 分钟不动告警 |
| 3 | 告警去重 | ✅ 同类未解决不重复记录 |
| 4 | 告警解决 | ✅ admin resolve API |

## 六、管理 API（X-Admin-Token）

| # | 端点 | 功能 |
|---|------|------|
| 1 | POST /admin/clients | 注册业务方（api_key + secret 只返回一次） |
| 2 | GET /admin/clients | 业务方列表 |
| 3 | POST /admin/coins | 注册币种（合约/精度/费率/审批阈值） |
| 4 | GET /admin/coins | 币种列表 |
| 5 | POST /admin/addresses/pool | 预生成地址池 |
| 6 | GET /admin/addresses | 地址池列表（状态筛选） |
| 7 | GET /admin/hot-wallet | 热钱包余额 |
| 8 | GET /admin/dashboard | 汇总统计 |
| 9 | GET /admin/withdrawals | 提现列表 |
| 10 | POST /admin/withdrawals/:id/approve | 大额审批通过 |
| 11 | POST /admin/withdrawals/:id/reject | 大额审批拒绝 |
| 12 | POST /admin/withdrawals/:id/retry | 失败重试 |
| 13 | GET /admin/deposits | 充值列表 |
| 14 | POST/GET /admin/cold-wallets | 冷钱包登记/列表 |
| 15 | POST /admin/sweeps | 热→冷归集触发 |
| 16 | GET /admin/alerts | 告警列表 |

## 七、业务 API（HMAC 认证）

| # | 端点 | 功能 |
|---|------|------|
| 1 | POST /v1/addresses | 分配充值地址 |
| 2 | POST /v1/withdrawals | 提现申请 |
| 3 | GET /v1/withdrawals/:id | 提现状态 |
| 4 | GET /v1/deposits?address= | 地址充值记录 |
| 5 | GET /v1/health | 健康检查（免认证） |

## 八、React 管理后台

| # | 页面 | 功能 |
|---|------|------|
| 1 | Login | Admin Token 登录 |
| 2 | Dashboard | 充提总额/笔数/待审批数 |
| 3 | 客户端 | 注册（secret 一次性展示）/列表 |
| 4 | 币种 | CRUD + 审批阈值配置 |
| 5 | 地址池 | 统计 + 批量生成 + 热钱包余额 |
| 6 | 充值 | 列表 + 确认数 |
| 7 | 提现 | 状态筛选 + 批准/拒绝/重试按钮 |
| 8 | 冷钱包 | 登记 + 归集操作 |
| 9 | 告警 | 列表 + 标记解决 |

## 九、测试

| # | 测试 | 覆盖 |
|---|------|------|
| 1 | HMAC 中间件 | 成功/错误签名/过期时间戳/nonce 重放/未知 key |
| 2 | 提现审批流 | 阈值判断/批准/拒绝/双批拦截/幂等 |
| 3 | TRON 工具 | 地址编解码往返/签名格式/ABI 编码 |
| 4 | AES 加密 | 加解密往返 |
| 5 | 冒烟脚本 | scripts/smoke.sh 全流程含审批 |

## 十、对接现状

| 项目 | 状态 | 对接点 |
|------|:---:|--------|
| Exchange | ✅ | 充值地址分配 / 充值 webhook 入账 / 提现审批提交 |
| Payfin | ✅ | 订单地址分配 / 充值 webhook（订单 paid 链）/ settlement 提交 |

## Roadmap

- [ ] EVM 链扫描器接入（配置已就绪）
- [ ] Nile 测试网真实链上闭环验证
- [ ] 冷钱包离线签名工具
- [ ] 自动归集定时任务
- [ ] 主网切换
