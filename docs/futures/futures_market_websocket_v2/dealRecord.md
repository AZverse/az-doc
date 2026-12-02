---
title: "Trade record"
sidebar_position: 8
sidebar_label: "Trade record"
---

**request**

format: deal@\{symbol\}

eg: deal@btc\_usdt

rate: real

**Response**

```json
{
    "ch": "deal",              // channel family
    "event": "deal@btc_usdt",  // subscription string
    "data": {
        "s": "btc_usdt",       // symbol
        "p": "43000",          // price
        "a": "0.21",           // quantity (base)
        "m": "BID",            // taker side: BID or ASK
        "t": 1655992403617     // time
    }
}
```
