---
title: "獲取 RPI 深度數據"
sidebar_position: 4.5
sidebar_label: "獲取 RPI 深度數據"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/depth/rpi`</span>

> **RPI 深度（包含 RPI 訂單）。** RPI 訂單是只掛單（post-only）的訂單，只能與零售吃單成交。RPI 視圖 = 普通（非 RPI）掛單 **加上** 不與對側普通最優價交叉的 RPI 掛單：RPI 買單僅在價格低於普通賣一時顯示，RPI 賣單僅在價格高於普通買一時顯示（對側沒有普通掛單時，本側 RPI 掛單全部顯示）。
>
> 每檔為 `[price, total, nonRpi]`：
> * `nonRpi`：該價位的普通（非 RPI）掛單量；數值為 0 表示該檔只有 RPI 掛單。
> * `total`：`nonRpi` + 可見的 RPI 掛單量。該價位的 RPI 掛單量 = `total - nonRpi`。
>
> `total` 為 0 的檔位不返回。
>
> 不含 RPI 訂單的普通深度請見 [獲取深度數據（非 RPI）](./3depth.md)。

#### **限流規則**
10/s/ip <br> 注：此方法不需要簽名

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易對  eg:btc_usdt |  |
| limit | `number` | false | 50 | 有效最小100條：小於100的值（包括默認值50）按100處理 | 1~1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": {
    "symbol": "btc_usdt",
    "timestamp": 1662445330524,
    "lastUpdateId": 1662445330525,     //最後更新記錄
    "bids": [                               //買單，每檔 [價格, total, nonRpi]
      [
        "200.5000",                         //price
        "1.200000",                         //total
        "0.000000"                          //nonRpi  (該價位只有 RPI 掛單：nonRpi = 0)
      ],
      [
        "200.0000",
        "1.996000",
        "0.996000"                          //普通 + RPI：RPI 掛單量 = total - nonRpi
      ],
      [
        "100.0000",
        "0.001000",
        "0.001000"                          //只有普通掛單：total = nonRpi
      ]
    ],
    "asks": []                              //賣單，每檔 [價格, total, nonRpi]
  }
}
```
