---
title: "Limited depth (Non-RPI)"
sidebar_position: 9
sidebar_label: "Limited depth (Non-RPI)"
---

> **Non-RPI depth.** `depth*` channels push the regular order book only; RPI orders are **not** included. For depth including RPI orders, see [Limited depth (RPI)](./rpiLimitDepth.md).

**request**

&nbsp;

format: depth5@\{symbol\} / depth10@\{symbol\} / depth20@\{symbol\} / depth50@\{symbol\} / depth100@\{symbol\}

(the level is part of the channel name; supported levels are 5 / 10 / 20 / 50 / 100. The legacy form `depth@<symbol>,<level>` is also accepted; for that form `event` is echoed as `depth@<symbol>,<level>` (e.g. `depth@btc_usdt,20`) rather than `depth<level>@<symbol>`, and an optional third segment (interval: 100 / 250 / 500 / 1000, with or without `ms`) is accepted but ignored.)

eg: depth20@btc\_usdt

rate: real (the server throttles high-frequency symbols)

Each frame is a full top-N snapshot (whole-book replace, no increments). The envelope `ch` is the family name `depth`; `event` is the subscription string (e.g. `depth20@btc_usdt`; for the legacy form, `depth@btc_usdt,20`). `data.id` is the matching-engine updateId as a **string** version marker (a different source from the full-depth channel's local `u`).

**Response**

```json
{
    "ch": "depth",                 // channel family
    "event": "depth20@btc_usdt",   // subscription string
    "data": {
        "id": "12345678",          // matching updateId (string version marker)
        "s": "btc_usdt",           // symbol
        "a": [                     // asks (sell order) [0]price [1]quantity
            [
                "34000",
                "1.2"
            ],
            [
                "34001",
                "2.3"
            ]
        ],
        "b": [                     // bids (buy order) [0]price [1]quantity
            [
                "32000",
                "0.2"
            ],
            [
                "31000",
                "0.5"
            ]
        ],
        "t": 1657699200000         // time (ms)
    }
}
```
