---
title: "Index price"
sidebar_position: 15
sidebar_label: "Index price"
---

**request**

format: index_price@\{symbol\}

eg: index_price@btc\_usdt

rate: once per second (1000ms)

Uses the same `{ch, event, data}` envelope as every other channel (family `ch` = `index_price`); the price is pushed strictly once per second.

**Response**

```json
{
    "ch": "index_price",                // channel family
    "event": "index_price@btc_usdt",    // subscription string
    "data": {
        "s": "btc_usdt",                // trading pair
        "p": "63601.87",                // index price
        "t": 1785221435078              // timestamp
    }
}
```
