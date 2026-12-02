---
title: "標記價格"
sidebar_position: 16
sidebar_label: "標記價格"
---

**請求**

語法: mark_price@\{symbol\}

示例: mark_price@btc\_usdt

速率: 每秒一次（1000ms）

與其它頻道一樣使用統一 `{ch, event, data}` 信封（族名 `ch` = `mark_price`）；價格嚴格每秒下發。

**Response**

```json
{
    "ch": "mark_price",                // 頻道族
    "event": "mark_price@btc_usdt",    // 訂閱串
    "data": {
        "s": "btc_usdt",               // 交易對
        "p": "63584.0",                // 標記價
        "t": 1785221435078             // 時間戳
    }
}
```
