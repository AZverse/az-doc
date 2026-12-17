---
title: "獲取交易對的 RPI 深度信息"
sidebar_position: 10.5
sidebar_label: "獲取交易對的 RPI 深度信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/depth/rpi`</span>

> **RPI 深度（包含 RPI 訂單）。** RPI 訂單是只掛單（post-only）的訂單，只能與零售吃單成交。RPI 視圖 = 普通（非 RPI）掛單 **加上** 不與對側普通最優價交叉的 RPI 掛單：RPI 買單僅在價格低於普通賣一時顯示，RPI 賣單僅在價格高於普通買一時顯示（對側沒有普通掛單時，本側 RPI 掛單全部顯示）。
>
> 每檔為 `[price, total, nonRpi]`：
> * `nonRpi`：該價位的普通（非 RPI）掛單量；數值為 0 表示該檔只有 RPI 掛單。
> * `total`：`nonRpi` + 可見的 RPI 掛單量。該價位的 RPI 掛單量 = `total - nonRpi`。
>
> `total` 為 0 的檔位不返回。
>
> 不含 RPI 訂單的普通深度請見 [獲取交易對的深度信息（非 RPI）](./getDepth.md)。

#### **限流規則**
10/s/ip <br> 注：此方法不需要簽名

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| level | `integer` | true | N/A | 檔位（min:1,max:1000） |  |

**Java**

```java
public void getRpiDepth() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/q/depth/rpi?symbol=btc_usdt&level=20");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": null,
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "t": 1761979495332,  //時間戳
        "s": "btc_usdt",     //交易對
        "u": 1761965792147,  //updateId
        "b": [               //買盤，每檔 [價格, total, nonRpi]
            [
                "109923.4",  //price
                "5.2",       //total
                "0"          //nonRpi  (該價位只有 RPI 掛單：nonRpi = 0)
            ],
            [
                "109923.0",
                "18679",
                "18600"      //普通 + RPI：RPI 掛單量 = total - nonRpi
            ]
        ],
        "a": [               //賣盤，每檔 [價格, total, nonRpi]
            [
                "109923.5",
                "1773",
                "1773"       //只有普通掛單：total = nonRpi
            ]
        ]
  }
}
```
