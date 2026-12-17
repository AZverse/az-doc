---
title: "有限深度（RPI）"
sidebar_position: 9
sidebar_label: "有限深度（RPI）"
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
> 不含 RPI 订单的同类频道：[有限深度（非 RPI）](./limitDepth.md)。

**请求**

语法: rpi_depth5@\{symbol\} / rpi_depth10@\{symbol\} / rpi_depth20@\{symbol\} / rpi_depth50@\{symbol\} / rpi_depth100@\{symbol\}

示例: rpi\_depth20@btc\_usdt

速率: 实时（节流，约 100ms）

每帧为 RPI 视图的 top-N 全量（整本替换，无增量）。信封 `ch` 为 `rpi_depth`；`event` 为订阅串（如 `rpi_depth20@btc_usdt`）。`data.id` 为撮合 updateId，以**字符串**形式作为版本标记。支持档位 5 / 10 / 20 / 50 / 100；**不接受**逗号参数（如 `rpi_depth@btc_usdt,20`）。

**Response**

```json
{
    "ch": "rpi_depth",                 // 频道族名
    "event": "rpi_depth20@btc_usdt",   // 订阅串
    "data": {
        "id": "12345678",              // 撮合 updateId（字符串版本标记）
        "s": "btc_usdt",               // 交易对
        "a": [                         // 卖单 [0]价格 [1]total [2]nonRpi
            ["34000", "1.5", "1.2"],
            ["34001", "2.3", "2.3"]
        ],
        "b": [                         // 买单 [0]价格 [1]total [2]nonRpi
            ["33999.5", "0.8", "0"],
            ["32000", "0.2", "0.2"]
        ],
        "t": 1657699200000             // 时间（ms）
    }
}
```
