---
title: "指數價格"
sidebar_position: 15
sidebar_label: "指數價格"
---

**請求**

語法: index_price@\{symbol\}

示例: index_price@btc\_usdt

速率: 每秒一次（1000ms）

與其它頻道一樣使用統一 `{ch, event, data}` 信封（族名 `ch` = `index_price`）；價格嚴格每秒下發。

**Response**

```json
{
    "ch": "index_price",                // 頻道族
    "event": "index_price@btc_usdt",    // 訂閱串
    "data": {
        "s": "btc_usdt",                // 交易對
        "p": "63601.87",                // 指數價
        "t": 1785221435078              // 時間戳
    }
}
```
