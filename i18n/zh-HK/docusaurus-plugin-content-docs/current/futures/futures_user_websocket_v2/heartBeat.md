---
title: "心跳與限制"
sidebar_position: 5
sidebar_label: "心跳與限制"
---

**心跳**

客戶端週期性發送純文本 `ping`（文本幀，非 JSON，建議 <= 30s 一次），服務端回覆純文本 `pong`。連接在**空閒 60s**（無入站幀）後被斷開。

---

**連接與限流**

* 併發連接數按賬號與按客戶端 IP 分別設上限；超限時握手被 **HTTP 429** 拒絕。
* 每連接的入站消息按速率限流（`ping` 也計入）。超限時服務端 in-band 返回 `{"id":null,"code":429,"msg":"rate_limited"}`。
* 每連接的訂閱數也可能設上限；超訂閱返回 `code:400` 應答。

**ping**

```text
ping
```

**pong**

```text
pong
```
