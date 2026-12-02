---
title: "基本信息"
sidebar_position: 1
sidebar_label: "基本信息"
---

#### **基地址**


**生产环境: wss://s-ws.azverse.net/spot/public**

**生产环境: wss://s-ws.azverse.xyz/spot/public**

**测试环境: wss://s-ws.az-qa2.xyz/spot/public**


---


#### **协议**


* 订阅：`{"method":"subscribe","params":["ticker@btc_usdt"],"id":<n>}`；成功应答 `{"id":<n>,"code":200,"msg":"success"}`，失败应答 `{"id":<n>,"code":400,"msg":"<token>"}`（被限流时为 `429`/`rate_limited`）。

* **每一帧推送都是统一信封 `{ch, event, data}`**：`ch` 为频道族名（分发键——同一 `ch` ⇒ 同一 `data` 结构），`event` 为归一后的订阅串（据此对回自己的订阅），`data` 为载荷（单 symbol 频道为对象，`tickers` 等批量频道为数组）。仅出现非 null 字段。

* 心跳：文本 `ping` -> 文本 `pong`，或 JSON `{"method":"ping"}` -> `{"pong":<ts>}`；空闲超时断连。

* 频道内 symbol 用小写下划线，如 `btc_usdt`。

* 全深度采用订阅即下发快照 + 增量（服务端在重启 / 客户端落后时主动重发快照）；无需 REST 拉快照。全深度族的 `ch` 为 `depth_update`；定档深度（`depth5|depth10|depth20|depth50|depth100`）的族 `ch` 为 `depth`。
