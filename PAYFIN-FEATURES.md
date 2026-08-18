# Payfin 功能列表

> 独立部署的商户支付网关 — Go 1.22+ / Gin / GORM / PostgreSQL / Redis
> 商户账本 + 支付订单，地址分配和链上操作通过 Custody Service HMAC API 完成

## 一、商户系统

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 商户创建 | ✅ | 管理员后台手动创建（公开注册已禁用） |
| 2 | 商户审核 | ✅ | approve / suspend + 审核备注 |
| 3 | 商户费率 | ✅ | 每商户独立费率（默认 0.5%） |
| 4 | 最小结算额 | ✅ | 每商户可配置（默认 50） |
| 5 | API Key 签发 | ✅ | 创建商户时自动生成，Secret 仅显示一次 |
| 6 | API Key 禁用 | ✅ | 商户自助禁用 / 管理员冻结 |
| 7 | Secret 加密存储 | ✅ | AES-256-GCM，主密钥环境变量注入 |
| 8 | HMAC 认证 | ✅ | HMAC-SHA256(body+nonce+timestamp) |

## 二、支付订单

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 创建订单 | ✅ | `POST /api/v1/payment/order/create`（HMAC） |
| 2 | 订单幂等 | ✅ | 相同 merchant_order_id 返回已有订单 |
| 3 | 订单查询 | ✅ | 按 order_id / merchant_order_id / payment_token |
| 4 | 订单状态机 | ✅ | pending → confirming → paid / expired / cancelled |
| 5 | 支付 Token | ✅ | 48 位随机 hex，公开接口防扫描 |
| 6 | 地址分配 | ✅ | 通过 Custody AllocateAddress（external_ref 幂等） |
| 7 | 地址映射 | ✅ | deposit_addresses 本地记录（webhook 按地址找商户） |
| 8 | 地址大小写兼容 | ✅ | EVM 地址精确匹配 + 忽略大小写回退 |
| 9 | 订单过期 | ✅ | 默认 15 分钟，可配置 |

## 三、H5 支付页面

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 公开访问 | ✅ | `GET /pay/:token` 无需登录 |
| 2 | QR 二维码 | ✅ | 前端自动生成收款二维码 |
| 3 | 金额币种显示 | ✅ | 金额 + 币种 + 网络 |
| 4 | 倒计时 | ✅ | 实时剩余支付时间 |
| 5 | 状态轮询 | ✅ | 每 3 秒轮询，公开接口 |
| 6 | 支付成功跳转 | ✅ | 自动跳转 return_url |
| 7 | 订单过期提示 | ✅ | |
| 8 | 一键复制地址 | ✅ | |

## 四、充值入账

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | Custody Webhook 接收 | ✅ | `POST /api/v1/custody/webhook`（HMAC 验签） |
| 2 | 自动入账 | ✅ | 余额乐观锁 + 事务 + 3 次重试 |
| 3 | 交易流水 | ✅ | transaction_logs 记录 before/after |
| 4 | 手续费 | ✅ | 自动计算 fee_records（商户费率） |
| 5 | 订单匹配 | ✅ | 按地址匹配 → 订单 paid → 触发商户回调 |
| 6 | 充值幂等 | ✅ | tx_hash 唯一索引 |
| 7 | 多币种余额 | ✅ | merchant_balances 按 (merchant, coin) 唯一 |

## 五、回调通知

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 支付成功通知 | ✅ | 入账后自动触发商户 webhook |
| 2 | HMAC 签名 | ✅ | 商户可验证回调来源 |
| 3 | 重试机制 | ✅ | 最多 8 次，间隔 60s ~ 12h |
| 4 | 回调日志 | ✅ | callback_logs 记录请求/响应/状态 |
| 5 | 手动补发 | ✅ | RetryCallback 按日志 ID |

## 六、结算/提现

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 结算申请 | ✅ | HMAC API，乐观锁扣 available → pending |
| 2 | 结算查询 | ✅ | 商户历史记录分页 |
| 3 | 管理员审批 | ✅ | 先提交 Custody → 成功才改 processing |
| 4 | Custody 出款提交 | ✅ | CreateWithdrawal，external_ref = st:{id} |
| 5 | 状态同步 | ✅ | custody webhook → completed / rejected |
| 6 | 终态保护 | ✅ | completed/rejected 不可回退（防重放） |
| 7 | 审批前置校验 | ✅ | 非 pending 拒绝审批；custody 未配置拒绝 |

## 七、系统管理后台（Web UI）

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | 管理员登录 | ✅ | 用户名+密码（bcrypt + Redis session） |
| 2 | 仪表盘 | ✅ | 商户数/订单数/待支付统计 |
| 3 | 商户管理 | ✅ | 创建（自动发 API Key）/ 冻结 |
| 4 | 订单管理 | ✅ | 全部订单列表 |

## 八、商户后台（Web UI）

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | API Key 登录 | ✅ | 输入 API Key 换取 session |
| 2 | 仪表盘 | ✅ | 订单数 + 余额 + 结算记录 |
| 3 | 下单 Demo | ✅ | 币种/链双下拉框，可视化创建订单 |
| 4 | 订单列表 | ✅ | 商户自己的订单 |

## 九、管理 API（X-Admin-Key）

| # | 功能 | 状态 |
|---|------|:---:|
| 1 | 商户 CRUD + 审核 + 费率 | ✅ |
| 2 | 订单列表/详情/手动确认 | ✅ |
| 3 | 结算列表/审批 | ✅ |
| 4 | 交易统计 | ✅ |

## 十、安全机制

| # | 功能 | 状态 | 说明 |
|---|------|:---:|------|
| 1 | HMAC 双通道认证 | ✅ | 商户 API + Custody 客户端 |
| 2 | Webhook 签名验证 | ✅ | HMAC-SHA256 |
| 3 | AES-256-GCM secret 加密 | ✅ | API Key Secret 可逆加密存储 |
| 4 | bcrypt 管理员密码 | ✅ | |
| 5 | Redis 滑动窗口限流 | ✅ | 公开 30/min，商户 1000/min |
| 6 | Nonce 防重放 | ✅ | Redis SetNX，5 分钟窗口 |
| 7 | payment_token 防扫描 | ✅ | 48 位随机 hex |
| 8 | 乐观锁防并发超扣 | ✅ | version 字段 + 重试 |
| 9 | 结算状态机防回退 | ✅ | 终态保护 |
| 10 | 敏感字段隐藏 | ✅ | json:"-" 标记 |

## 十一、多链支持

| 链 | 币种符号 | 地址格式 | 状态 |
|----|---------|---------|------|
| TRON (TRC20) | USDT | T... (base58check) | ✅ 全链路 |
| BSC (BNB Chain) | USDT-BSC | 0x... (EIP-55) | ✅ 全链路 |
| ETH (Ethereum) | USDT-ETH | 0x... (EIP-55) | ✅ 全链路 |
| Polygon | （配置就绪） | 0x... | ⚠️ 待接入 |

## 待实现

| 功能 | 说明 |
|------|------|
| 商户结算明细 API | settlement_items 表已建，接口未写完 |
| 交易统计报表 | 仅基础统计（商户数/订单数） |
| 商户后台结算页面 | 仅 API，无前端页面 |
