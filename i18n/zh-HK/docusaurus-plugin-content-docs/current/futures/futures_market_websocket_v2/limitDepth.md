---
title: "有限深度（非 RPI）"
sidebar_position: 9
sidebar_label: "有限深度（非 RPI）"
---

> **非 RPI 深度。** `depth*` 頻道只推送普通掛單，**不包含** RPI 訂單。如需包含 RPI 訂單的深度，請見 [有限深度（RPI）](./rpiLimitDepth.md)。

**請求**

&nbsp;

語法: depth5@\{symbol\} / depth10@\{symbol\} / depth20@\{symbol\} / depth50@\{symbol\} / depth100@\{symbol\}

（檔位併入頻道名；支持檔位 5 / 10 / 20 / 50 / 100。亦接受舊格式 `depth@<symbol>,<level>`；使用舊格式訂閱時，`event` 回顯爲 `depth@<symbol>,<level>`（如 `depth@btc_usdt,20`），不會變成 `depth<level>@<symbol>`；可選的第三段 interval（100 / 250 / 500 / 1000，可帶 `ms`）會被接受但忽略。）

示例: depth20@btc\_usdt

速率: 實時（服務端對高頻 symbol 節流）

每幀爲該檔位 top-N 全量快照（整本替換，無增量）。信封 `ch` 爲族名 `depth`；`event` 爲訂閱串（如 `depth20@btc_usdt`；舊格式爲 `depth@btc_usdt,20`）。`data.id` 爲撮合 updateId，以**字符串**作爲版本標記（與全深度頻道的本地 `u` 不同源）。

**Response**

```json
{
    "ch": "depth",                 // 頻道族
    "event": "depth20@btc_usdt",   // 訂閱串
    "data": {
        "id": "12345678",          // 撮合 updateId(字符串版本標記)
        "s": "btc_usdt",           // symbol
        "a": [                     // asks 賣盤 [0]價格 [1]數量
            [
                "34000",
                "1.2"
            ],
            [
                "34001",
                "2.3"
            ]
        ],
        "b": [                     // bids 買盤 [0]價格 [1]數量
            [
                "32000",
                "0.2"
            ],
            [
                "31000",
                "0.5"
            ]
        ],
        "t": 1657699200000         // 時間(ms)
    }
}
```
