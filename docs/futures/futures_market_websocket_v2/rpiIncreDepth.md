---
title: "Incremental depth (RPI)"
sidebar_position: 10.5
sidebar_label: "Incremental depth (RPI)"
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
> The same channel without RPI orders: [Incremental depth (Non-RPI)](./increDepth.md).

**request**

format: rpi\_depth@\{symbol\}

eg: rpi\_depth@btc\_usdt

rate: snapshot on subscribe, then deltas (~100ms)

Subscribe pushes a full RPI-view snapshot first, then deltas. A `snapshot` frame may also arrive at any later time (the server re-pushes it when the book is fully reloaded); when it does, replace your local book with it. The envelope `ch` is `rpi_depth_update`; `event` is `rpi_depth@<symbol>`.

* `u` = local sequence of the RPI channel (per symbol; each delta frame +1, a snapshot does **not** advance `u`, so the next delta's `pu` equals the snapshot's `u`). It is independent of the `u` of `depth@<symbol>` and is **not** the matching updateId.

* `pu` = the previous frame's `u` (delta frames only; snapshot has no `pu`). If `pu` does not equal the last `u` you received, resubscribe to get a new snapshot.

* `b`/`a` levels `[price, total, nonRpi]`: `total == "0"` removes the level, otherwise upsert.

**snapshot**

```json
{
    "ch": "rpi_depth_update",
    "event": "rpi_depth@btc_usdt",
    "data": {
        "s": "btc_usdt",
        "type": "snapshot",
        "u": 1024,
        "b": [ ["33999.5","0.8","0"], ["32000","0.2","0.2"] ],
        "a": [ ["34000","1.5","1.2"], ["34001","2.3","2.3"] ],
        "ts": 1657699200000
    }
}
```

**delta**

```json
{
    "ch": "rpi_depth_update",          // channel family
    "event": "rpi_depth@btc_usdt",     // subscription string
    "data": {
        "s": "btc_usdt",               // symbol
        "type": "delta",               // snapshot | delta
        "u": 1025,                     // RPI channel local sequence (+1)
        "pu": 1024,                    // previous frame u (delta only)
        "b": [                         // bids [0]price [1]total [2]nonRpi, total "0" = remove
            ["33999.5", "0", "0"]
        ],
        "a": [                         // asks [0]price [1]total [2]nonRpi
            ["34000", "1.2", "1.2"]
        ],
        "ts": 1657699200010            // time (ms)
    }
}
```
