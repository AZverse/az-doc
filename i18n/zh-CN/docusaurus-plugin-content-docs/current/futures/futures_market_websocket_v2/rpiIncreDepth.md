---
title: "增量深度（RPI）"
sidebar_position: 10.5
sidebar_label: "增量深度（RPI）"
---

> **RPI 深度（包含 RPI 订单）。** RPI 订单是只挂单（post-only）的订单，只能与零售吃单成交。RPI 视图 = 普通（非 RPI）挂单 **加上** 不与对侧普通最优价交叉的 RPI 挂单：RPI 买单仅在价格低于普通卖一时显示，RPI 卖单仅在价格高于普通买一时显示（对侧没有普通挂单时，本侧 RPI 挂单全部显示）。
>
> 每档为 `[price, total, nonRpi]`：
> * `nonRpi`：该价位的普通（非 RPI）挂单量；数值为 0 表示该档只有 RPI 挂单。
> * `total`：`nonRpi` + 可见的 RPI 挂单量。该价位的 RPI 挂单量 = `total - nonRpi`。
>
> `total` 为 0 的档位不返回。
>
> 相同数据的 REST 接口：[获取交易对的 RPI 深度信息](../futures_quotes/getDepthRpi.md)。
>
> 不含 RPI 订单的同类频道：[增量深度（非 RPI）](./increDepth.md)。

**请求**

语法: rpi\_depth@\{symbol\}

示例: rpi\_depth@btc\_usdt

速率: 订阅即下发快照，之后增量（~100ms）

订阅即下发 RPI 视图全量快照，之后推增量。之后任何时候都可能再收到 `snapshot` 帧（服务端整本重载时会重发），收到后用它整本替换本地簿。信封 `ch` 为 `rpi_depth_update`；`event` 为 `rpi_depth@<symbol>`。

* `u` = RPI 频道的本地下发序列（per-symbol；每个 delta 帧 +1，snapshot **不**推进 `u`，下一个 delta 的 `pu` 等于该 snapshot 的 `u`），与 `depth@<symbol>` 的 `u` 相互独立，**非**撮合 updateId。

* `pu` = 上一帧的 `u`（仅 delta 帧有；snapshot 无 `pu`）。若 `pu` 不等于上一次收到的 `u`，请重新订阅以获取新快照。

* `b`/`a` 档 `[价格, total, nonRpi]`：`total == "0"` 表示删除该档，否则 upsert。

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
    "ch": "rpi_depth_update",          // 频道族名
    "event": "rpi_depth@btc_usdt",     // 订阅串
    "data": {
        "s": "btc_usdt",               // 交易对
        "type": "delta",               // snapshot | delta
        "u": 1025,                     // RPI 频道本地序列（+1）
        "pu": 1024,                    // 上一帧 u（仅 delta）
        "b": [                         // 买单 [0]价格 [1]total [2]nonRpi, total 为 "0" 表示删除
            ["33999.5", "0", "0"]
        ],
        "a": [                         // 卖单 [0]价格 [1]total [2]nonRpi
            ["34000", "1.2", "1.2"]
        ],
        "ts": 1657699200010            // 时间（ms）
    }
}
```
