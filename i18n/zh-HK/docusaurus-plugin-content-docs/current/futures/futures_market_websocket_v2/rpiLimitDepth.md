---
title: "有限深度（RPI）"
sidebar_position: 9
sidebar_label: "有限深度（RPI）"
---

> **RPI 深度（包含 RPI 訂單）。** RPI 訂單是只掛單（post-only）的訂單，只能與零售吃單成交。RPI 視圖 = 普通（非 RPI）掛單 **加上** 不與對側普通最優價交叉的 RPI 掛單：RPI 買單僅在價格低於普通賣一時顯示，RPI 賣單僅在價格高於普通買一時顯示（對側沒有普通掛單時，本側 RPI 掛單全部顯示）。
>
> 每檔為 `[price, total, nonRpi]`：
> * `nonRpi`：該價位的普通（非 RPI）掛單量；數值為 0 表示該檔只有 RPI 掛單。
> * `total`：`nonRpi` + 可見的 RPI 掛單量。該價位的 RPI 掛單量 = `total - nonRpi`。
>
> `total` 為 0 的檔位不返回。
>
> 相同數據的 REST 接口：[獲取交易對的 RPI 深度信息](../futures_quotes/getDepthRpi.md)。
>
> 不含 RPI 訂單的同類頻道：[有限深度（非 RPI）](./limitDepth.md)。

**請求**

語法: rpi_depth5@\{symbol\} / rpi_depth10@\{symbol\} / rpi_depth20@\{symbol\} / rpi_depth50@\{symbol\} / rpi_depth100@\{symbol\}

示例: rpi\_depth20@btc\_usdt

速率: 實時（節流，約 100ms）

每幀為 RPI 視圖的 top-N 全量（整本替換，無增量）。信封 `ch` 為 `rpi_depth`；`event` 為訂閱串（如 `rpi_depth20@btc_usdt`）。`data.id` 為撮合 updateId，以**字符串**形式作為版本標記。支持檔位 5 / 10 / 20 / 50 / 100；**不接受**逗號參數（如 `rpi_depth@btc_usdt,20`）。

**Response**

```json
{
    "ch": "rpi_depth",                 // 頻道族名
    "event": "rpi_depth20@btc_usdt",   // 訂閱串
    "data": {
        "id": "12345678",              // 撮合 updateId（字符串版本標記）
        "s": "btc_usdt",               // 交易對
        "a": [                         // 賣單 [0]價格 [1]total [2]nonRpi
            ["34000", "1.5", "1.2"],
            ["34001", "2.3", "2.3"]
        ],
        "b": [                         // 買單 [0]價格 [1]total [2]nonRpi
            ["33999.5", "0.8", "0"],
            ["32000", "0.2", "0.2"]
        ],
        "t": 1657699200000             // 時間（ms）
    }
}
```
