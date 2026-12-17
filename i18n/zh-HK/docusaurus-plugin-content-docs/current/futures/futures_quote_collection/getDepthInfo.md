---
title: "獲取交易對深度信息（非 RPI）"
sidebar_position: 2
sidebar_label: "獲取交易對深度信息（非 RPI）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/cg/orderbook`</span>

> **非 RPI 深度。** 本接口只返回普通掛單，**不包含** RPI 訂單。如需包含 RPI 訂單的深度，請見 [獲取交易對的 RPI 深度信息](../futures_quotes/getDepthRpi.md)。

Note：這個方法不需要簽名

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對，例如BTC-USDT |  |
| level | `int` | false | 50 |  | 0-200 |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/cg/orderbook");
	System.out.println(text);
}
```

**Response**

```json
{
      "ticker_id": "BTC-USDT",
      "timestamp": 1761987036772,
      "bids": [
        [
          "110166.2",
          "16515"
        ]
      ],
      "asks": [
        [
          "110166.3",
          "7092"
        ]
      ]
}
```
