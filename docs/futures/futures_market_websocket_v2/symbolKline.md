---
title: "K-line"
sidebar_position: 9
sidebar_label: "K-line"
---

**request**

&nbsp;

format: kline\_\{interval\}@\{symbol\}

interval: 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 3d, 1w, 1M

eg: kline\_5m@btc\_usdt

rate: real

&nbsp;

The envelope `ch` is the family name `kline` (without the interval); the interval is in `event` and `data.i`.

**Response**

```json
{
    "ch": "kline",                 // channel family (no interval)
    "event": "kline_5m@btc_usdt",  // subscription string
    "data": {
        "s": "btc_usdt",           // symbol
        "p": "last",               // price type (last)
        "o": "110096.3",           // open price
        "c": "109933.6",           // close price
        "h": "110164.4",           // highest price
        "l": "109654.6",           // lowest price
        "v": "122187",             // quantity (base)
        "uv": "1344027.60259",     // volume (quote)
        "i": "5m",                 // interval
        "t": 1761998400000         // start time (ms)
    }
}
```
