# Custody Service 特有技术

> Custody（托管钱包）特有的技术实现。通用 Go 后端基础见 [TECH-STACK.md](TECH-STACK.md)。

## 一、密码学 — 核心亮点

### 1. 密钥对生成（go-ethereum/crypto）

```go
priv, _ := crypto.GenerateKey()          // secp256k1 私钥
pubKey := crypto.FromECDSAPub(&priv.PublicKey)
hash := crypto.Keccak256Hash(pubKey[1:]) // 公钥 Keccak256
rawAddr := hash[12:]                     // 后 20 字节 = 地址
```

**TRON 地址派生（T...）：** rawAddr 加 `0x41` 前缀 → 双 SHA256 取前 4 字节校验和 → base58 编码
**EVM 地址派生（0x...）：** hex 编码 + EIP-55 大小写校验

### 2. 私钥加密（AES-256-GCM）

```go
nonce(12B) + ciphertext + tag → base64 → 存 DB
主密钥：64-hex 直接解码，否则 SHA256(字符串) 派生
```

**要点：** GCM = 认证加密（防篡改），nonce 随机，密钥永不落代码。

### 3. TRON 链下签名协议（手写，无重型 SDK）

```
① POST /wallet/triggerconstantcontract
   参数: owner_address, contract_address,
         function_selector="transfer(address,uint256)",
         parameter = ABI(selector 0xa9059cbb + 32B地址 + 32B金额)
   → 返回 raw_data_hex

② txid = SHA256(hex_decode(raw_data_hex))

③ sig = crypto.Sign(txid, privKey)   // 65字节 r||s||v

④ tx["signature"] = [hex(sig)]
   POST /wallet/broadcasttransaction → tx_hash
```

**ABI 编码 transfer：** `a9059cbb` + 32字节左填充地址（TRON 21 字节）+ 32字节大端金额

**学习价值：** 理解"链下签名、链上验证"模式；`crypto.Sign` 的 65 字节格式恰好是 TRON 期望格式。

### 4. 余额查询

`triggerconstantcontract` + `balanceOf(address)` selector `70a08231` → constant_result[0] hex → big.Int

## 二、TRC20 扫描器

```
TronGrid 轮询（3s）
  → blocks/latest 拿最新块
  → blocks/{num}/transactions 拿交易
  → 匹配 trc20_transfers（contract_address + to_address）
  → 地址池命中 → 建 deposit 记录（12 确认）
  → 30s 复查循环：确认数够了 → confirmed → webhook
```

| 机制 | 说明 |
|------|------|
| DB 游标 | scan_cursors 表持久化，重启断点续扫 |
| 幂等 | tx_hash 唯一索引，重复推送直接跳过 |
| 地址状态 | 充值后标记 used（供归集使用） |

## 三、提现执行器状态机

```
pending ──► signed ──► broadcast ──► confirmed
   ▲                       │
   │                       └──► failed（可 retry 回 pending）
   │
pending_approval（大额）──approve──► pending
   │
   └──reject──► rejected（webhook 通知业务方）
```

- 执行器 10s 循环扫 pending 单 → 签名广播
- 确认轮询：GetTxInfo + LatestBlock，12 确认 → confirmed
- 失败自动重试入口 + 人工 retry API

## 四、Webhook 可靠投递

```
事件发生 → webhook_logs 落库（pending）
         → 立即投递一次
         → 失败: 指数退避 2s→4s→8s...→256s，最多 8 次
         → 后台 worker 每 30s 扫到期记录重发
```

| 机制 | 说明 |
|------|------|
| 持久化 | 重启不丢（先落库再投递） |
| 签名 | HMAC-SHA256(body)，业务方用 api_secret 验签 |
| 幂等 | 业务方按 tx_hash/status 幂等处理 |

## 五、风控体系

| 风控 | 实现 |
|------|------|
| 大额审批 | coin.approval_threshold，超过强制人工 |
| 黑名单 | blocked_addresses 表，提现前拦截 |
| 频次 | 每 client 24h 100 笔 |
| 冷却 | 同 external_ref 5 分钟 |
| 限额 | 每日金额限额 |
| 幂等 | external_ref 唯一，重试安全 |

## 六、冷热钱包

```
热钱包（地址池）          冷钱包（登记）
├── 私钥 AES 存 DB       ├── 只存地址
├── 服务自动签名出款      ├── 无私钥
└── 日常提现             └── 大额沉淀
        │
        └── 归集：热 → 冷（BalanceOf 查余额 → 全额转 → 广播）
```

## 七、React 管理后台（admin-web）

- Vite + React 19 + AntD 5，端口 5175
- X-Admin-Token 拦截器（localStorage），401 自动跳登录
- 9 页面：Login/Dashboard/Clients/Coins/Addresses/Deposits/Withdrawals/ColdWallets/Alerts
- 提现页：审批/拒绝/重试三操作

## 八、学习要点

1. `pkg/tron/tron.go` — 链下签名全流程（build → sign → broadcast）
2. `middleware/hmac.go` — HMAC 认证 + nonce 防重放
3. `service/client/client.go` — webhook 持久化队列 + 指数退避
4. `service/withdraw/withdraw.go` — 状态机 + 审批流 + 风控
5. `scanner/scanner.go` — 区块轮询 + 游标 + 确认数
