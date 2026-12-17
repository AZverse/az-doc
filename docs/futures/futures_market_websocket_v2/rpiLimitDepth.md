---
title: "Limited depth (RPI)"
sidebar_position: 9
sidebar_label: "Limited depth (RPI)"
---

> **RPI depth (includes RPI orders).** RPI orders are post-only orders that can only be filled by retail taker orders. The RPI view is the regular (non-RPI) order book **plus** the RPI orders that do not cross the best regular price on the opposite side: an RPI bid is shown only if its price is lower than the best regular ask, and an RPI ask only if its price is higher than the best regular bid (if there is no regular order on the opposite side, all RPI orders on this side are shown).
>
> Each level is `[price, total, nonRpi]`:
> * `nonRpi`: regular (non-RPI) quantity at this price; a value of 0 means the level only has RPI orders.
> * `total`: `nonRpi` + visible RPI quantity. The RPI quantity at this price is `total - nonRpi`.
>
> Levels whose `total` is 0 are not returned.
>
> The same data is available over REST: [Get RPI Depth Data of Trading Pairs](../futures_quotes/getDepthRpi.md).
>
> The same channel without RPI orders: [Limited depth (Non-RPI)](./limitDepth.md).

**request**

format: rpi_depth5@\{symbol\} / rpi_depth10@\{symbol\} / rpi_depth20@\{symbol\} / rpi_depth50@\{symbol\} / rpi_depth100@\{symbol\}

eg: rpi\_depth20@btc\_usdt

rate: real (throttled, ~100ms)

Each frame is a full top-N snapshot of the RPI view (whole-book replace, no increments). The envelope `ch` is `rpi_depth`; `event` is the subscription string (e.g. `rpi_depth20@btc_usdt`). `data.id` is the matching-engine updateId as a **string** version marker. Supported levels are 5 / 10 / 20 / 50 / 100; comma parameters (e.g. `rpi_depth@btc_usdt,20`) are **not** accepted.

**Response**

```json
{
    "ch": "rpi_depth",                 // channel family
    "event": "rpi_depth20@btc_usdt",   // subscription string
    "data": {
        "id": "12345678",              // matching updateId (string version marker)
        "s": "btc_usdt",               // symbol
        "a": [                         // asks [0]price [1]total [2]nonRpi
            ["34000", "1.5", "1.2"],
            ["34001", "2.3", "2.3"]
        ],
        "b": [                         // bids [0]price [1]total [2]nonRpi
            ["33999.5", "0.8", "0"],
            ["32000", "0.2", "0.2"]
        ],
        "t": 1657699200000             // time (ms)
    }
}
```
