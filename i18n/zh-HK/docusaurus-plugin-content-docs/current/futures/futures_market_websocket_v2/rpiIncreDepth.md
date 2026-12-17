---
title: "增量深度（RPI）"
sidebar_position: 10.5
sidebar_label: "增量深度（RPI）"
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
> 不含 RPI 訂單的同類頻道：[增量深度（非 RPI）](./increDepth.md)。

**請求**

語法: rpi\_depth@\{symbol\}

示例: rpi\_depth@btc\_usdt

速率: 訂閱即下發快照，之後增量（~100ms）

訂閱即下發 RPI 視圖全量快照，之後推增量。之後任何時候都可能再收到 `snapshot` 幀（服務端整本重載時會重發），收到後用它整本替換本地簿。信封 `ch` 為 `rpi_depth_update`；`event` 為 `rpi_depth@<symbol>`。

* `u` = RPI 頻道的本地下發序列（per-symbol；每個 delta 幀 +1，snapshot **不**推進 `u`，下一個 delta 的 `pu` 等於該 snapshot 的 `u`），與 `depth@<symbol>` 的 `u` 相互獨立，**非**撮合 updateId。

* `pu` = 上一幀的 `u`（僅 delta 幀有；snapshot 無 `pu`）。若 `pu` 不等於上一次收到的 `u`，請重新訂閱以獲取新快照。

* `b`/`a` 檔 `[價格, total, nonRpi]`：`total == "0"` 表示刪除該檔，否則 upsert。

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
    "ch": "rpi_depth_update",          // 頻道族名
    "event": "rpi_depth@btc_usdt",     // 訂閱串
    "data": {
        "s": "btc_usdt",               // 交易對
        "type": "delta",               // snapshot | delta
        "u": 1025,                     // RPI 頻道本地序列（+1）
        "pu": 1024,                    // 上一幀 u（僅 delta）
        "b": [                         // 買單 [0]價格 [1]total [2]nonRpi, total 為 "0" 表示刪除
            ["33999.5", "0", "0"]
        ],
        "a": [                         // 賣單 [0]價格 [1]total [2]nonRpi
            ["34000", "1.2", "1.2"]
        ],
        "ts": 1657699200010            // 時間（ms）
    }
}
```
