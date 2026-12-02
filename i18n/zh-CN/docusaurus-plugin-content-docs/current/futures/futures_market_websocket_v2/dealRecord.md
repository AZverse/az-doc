---
title: "成交记录"
sidebar_position: 8
sidebar_label: "成交记录"
---

**请求**

语法: deal@\{symbol\}

示例: deal@btc\_usdt

速率: 实时

**Response**

```json
{
    "ch": "deal",              // 频道族
    "event": "deal@btc_usdt",  // 订阅串
    "data": {
        "s": "btc_usdt",       // symbol
        "p": "43000",          // 价格
        "a": "0.21",           // 数量(base)
        "m": "BID",            // taker方向: BID或ASK
        "t": 1655992403617     // 时间
    }
}
```
