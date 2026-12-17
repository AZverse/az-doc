---
title: "Get Depth Info (Non-RPI)"
sidebar_position: 2
sidebar_label: "Get Depth Info (Non-RPI)"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/cg/orderbook`</span>

> **Non-RPI depth.** This endpoint returns the regular order book only; RPI orders are **not** included. For depth including RPI orders, see [Get RPI Depth Data of Trading Pairs](../futures_quotes/getDepthRpi.md).

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair, eg.BTC-USDT |  |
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
