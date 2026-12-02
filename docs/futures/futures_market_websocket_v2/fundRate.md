---
title: "Fund rate"
sidebar_position: 17
sidebar_label: "Fund rate"
---

**request**

format: fundrate@\{symbol\}

eg: fundrate@btc\_usdt

rate: 60s

`r` is the funding rate (the predicted rate is used when available); `nt` is the next funding time (present when a funding-rate schedule is configured).

**Response**

```json
{
    "ch": "fundrate",              // channel family
    "event": "fundrate@btc_usdt",  // subscription string
    "data": {
        "s": "btc_usdt",           // symbol
        "r": "0.0001",             // funding rate
        "t": 1655992403617,        // time (ms)
        "nt": 1655996003617        // next funding time (ms)
    }
}
```
