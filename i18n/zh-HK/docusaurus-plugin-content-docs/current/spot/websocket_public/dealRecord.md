---
title: "成交記錄"
sidebar_position: 8
sidebar_label: "成交記錄"
---

**請求**

語法: deal@\{symbol\}

示例: deal@btc\_usdt

速率: 實時

**Response**

```json
{
    "ch": "deal",              // 頻道族
    "event": "deal@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",       // symbol
        "p": "43000",          // 價格
        "a": "0.21",           // 數量(base)
        "m": "BID",            // taker方向: BID或ASK
        "t": 1655992403617     // 時間
    }
}
```
