# Exchange 特有技术

> Exchange（交易所）特有的技术实现。通用 Go 后端基础见 [TECH-STACK.md](TECH-STACK.md)。

## 一、Actor 模型撮合引擎 — 核心亮点

```
MatchingEngine (按 pair 路由)
    ├── PairActor #1 (BTC/USDT goroutine)
    ├── PairActor #2 (ETH/USDT goroutine)
    └── ...
```

| 文件 | 职责 |
|------|------|
| `engine/engine.go` | 引擎生命周期、actor 管理、成交记录环形缓冲 |
| `engine/actor.go` | 单 goroutine 事件循环：place/cancel 消息处理 |
| `engine/matcher.go` | 价格-时间优先撮合 + 手续费计算 |
| `engine/orderbook.go` | 内存订单簿（双向有序）+ 冰山订单 |

**消息流：**
```go
// 同步版：请求-响应
a.orderCh <- &actorMsg{msgType: "place", order: o, respCh: ch}
resp := <-ch

// 异步版：fire-and-forget，结果走 WebSocket
a.orderCh <- &actorMsg{msgType: "place", order: o, respCh: nil}
// actor 处理完 → BroadcastToUser("order_update", ...)
```

**设计精髓：** 不用锁，用"每个 pair 一条 goroutine 串行处理"消除竞争。p99 < 1ms。

## 二、异步下单模型（币安风格）

```
POST /spot/orders → 入库(freeze) → PlaceOrderAsync → 立即返回 pending
                                              │
                                    Actor 撮合 → 结算
                                              │
                                    WebSocket 推送 order_update
```
下单不再等撮合结果，用户体验与币安一致。

## 三、JWT 双 Token 认证

| Token | 有效期 | 用途 |
|-------|--------|------|
| access | 2h | API 调用 |
| refresh | 7d | 换新 access |

- 主动失效：Redis 黑名单 + DB 双写
- 登录 2 步：密码 → 验证码（2FA 风格）
- 设备管理：踢设备 = 黑名单该 token

## 四、WebSocket Hub（gorilla/websocket）

```go
type Hub struct {
    clients     map[*Client]bool                // 全部连接
    userClients map[uint64]map[*Client]bool     // per-user 路由
    broadcast   chan *channelMsg                // 消息总线
}
```

| 频道 | 类型 | 用途 |
|------|------|------|
| `trades:{pair}` | 公共 | 实时成交 |
| `orderbook:{pair}` | 公共 | 盘口变化 |
| `order_update` | 私有 | 个人订单结果（BroadcastToUser） |

前端 `useWS` context：登录自动连接，订阅/取消订阅生命周期管理。

## 五、前端 React 19 + Vite + AntD 5

| 技术 | 用途 |
|------|------|
| Vite | 构建/开发，proxy /api → :8180 |
| React Router | 路由 + MainLayout 嵌套 |
| AntD 5 | Table/Form/Tabs/Modal，darkAlgorithm 主题 |
| axios 拦截器 | 统一解包 {code,message,data} + token 注入 + 401 跳登录 |
| TradingView widget | K 线（iframe） |
| Canvas | 深度图手绘（DepthChart 组件） |
| i18n | en/zh-CN/zh-TW |

**管理后台 admin-web：** 同栈独立项目，用户/充提/币种/配置/公告管理。

## 六、合约交易特色

| 技术 | 说明 |
|------|------|
| 保证金计算 | U本位：price × qty / leverage |
| 爆仓引擎 | 独立进程 cmd/liquidation，标记价触发 |
| 资金费率 | 8h 结算：多空失衡 × 系数，±0.375% 上限 |
| 合成订单 | 合约单转 SpotOrder 进同一撮合引擎 |

## 七、行情数据接入

- MEXC/Binance 公共 API（ticker/klines/orderbook）
- 5s Redis 缓存防限流
- K 线前端用 TradingView iframe（免 license）

## 八、学习要点

1. `engine/actor.go` — Go 并发的教科书：channel 事件循环 + 优雅退出
2. `engine/matcher.go` — 撮合算法（价格-时间优先、冰山、手续费）
3. `middleware/` — 认证/限流/CORS 中间件链
4. `web/src/contexts/WebSocketContext.tsx` — React 实时数据流
