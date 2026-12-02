---
title: "标记价格"
sidebar_position: 16
sidebar_label: "标记价格"
---

**请求**

语法: mark_price@\{symbol\}

示例: mark_price@btc\_usdt

速率: 每秒一次（1000ms）

与其它频道一样使用统一 `{ch, event, data}` 信封（族 `ch` = `mark_price`）；价格严格每秒下发。

**Response**

```json
{
    "ch": "mark_price",                // 频道族
    "event": "mark_price@btc_usdt",    // 订阅串
    "data": {
        "s": "btc_usdt",               // 交易对
        "p": "63584.0",                // 标记价
        "t": 1785221435078             // 时间戳
    }
}
```
