---
title: "有限深度（非 RPI）"
sidebar_position: 9
sidebar_label: "有限深度（非 RPI）"
---

> **非 RPI 深度。** `depth*` 频道只推送普通挂单，**不包含** RPI 订单。如需包含 RPI 订单的深度，请见 [有限深度（RPI）](./rpiLimitDepth.md)。

**请求**

&nbsp;

语法: depth5@\{symbol\} / depth10@\{symbol\} / depth20@\{symbol\} / depth50@\{symbol\} / depth100@\{symbol\}

（档位并入频道名；支持档位 5 / 10 / 20 / 50 / 100。旧写法 `depth@<symbol>,<level>` 也被接受；使用旧写法订阅时，`event` 回显为 `depth@<symbol>,<level>`（如 `depth@btc_usdt,20`），不会变成 `depth<level>@<symbol>`；可选的第三段 interval（100 / 250 / 500 / 1000，可带 `ms`）会被接受但忽略。）

示例: depth20@btc\_usdt

速率: 实时（服务端对高频 symbol 节流）

每帧为该档位 top-N 全量（整本替换，无增量）。信封 `ch` 为族名 `depth`；`event` 为订阅串（如 `depth20@btc_usdt`；旧写法为 `depth@btc_usdt,20`）。`data.id` 为撮合 updateId，以**字符串**形式作为版本标记（与全深度频道的本地 `u` 不同源）。

**Response**

```json
{
    "ch": "depth",                 // 频道族
    "event": "depth20@btc_usdt",   // 订阅串
    "data": {
        "id": "12345678",          // 撮合 updateId(字符串版本标记)
        "s": "btc_usdt",           // symbol
        "a": [                     // asks 卖盘 [0]价格 [1]数量
            [
                "34000",
                "1.2"
            ],
            [
                "34001",
                "2.3"
            ]
        ],
        "b": [                     // bids 买盘 [0]价格 [1]数量
            [
                "32000",
                "0.2"
            ],
            [
                "31000",
                "0.5"
            ]
        ],
        "t": 1657699200000         // 时间(ms)
    }
}
```
