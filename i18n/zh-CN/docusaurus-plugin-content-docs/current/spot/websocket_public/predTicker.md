---
title: "预测行情 ticker"
sidebar_position: 15
sidebar_label: "预测行情 ticker"
---

**请求**

语法: pred_ticker@\{symbol\}

示例: pred_ticker@nvdabb\_usdt

速率: 实时

预测市场 ticker。仅对预测市场 symbol 有效（预测 symbol 被排除在普通 `ticker` 频道之外）。`bp`/`ap` 为买卖一价，`c` 为最新价。

**Response**

```json
{
    "ch": "pred_ticker",                // 频道族
    "event": "pred_ticker@nvdabb_usdt", // 订阅串
    "data": {
        "s": "nvdabb_usdt",             // symbol
        "bp": "0.62",                   // 买一价
        "ap": "0.64",                   // 卖一价
        "c": "0.63"                     // 最新价
    }
}
```
