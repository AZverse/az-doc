---
title: "Get active position information"
sidebar_position: 7
sidebar_label: "Get active position information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pairs (query the position information of all trading pairs when not uploaded) |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/user/v1/getMarketConfig");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": {
    "args": [],
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
      "autoMargin": false, // Whether to automatically call margin
      "availableCloseSize": 0, // Available quantity (base coin)
      "breakPrice": 0, // Blowout price
      "calMarkPrice": 0, // Calculated mark price
      "closeOrderSize": 0, // Quantity of open order (base coin)
      "contractType": "", // Contract Types: PERPETUAL (Perpetual Contract), PREDICT (Predict Contract)
      "entryPrice": 0, // Average opening price
      "floatingPL": 0, // Unrealized profit or loss
      "isolatedMargin": 0, // Warehouse-by-warehouse margin
      "leverage": 0, // Leverage ratio
      "openOrderMarginFrozen": 0, // Occupation of deposit for opening order
      "openOrderSize": 0, // Opening warehouse orders occupied
      "positionSide": "", // Position direction
      "positionSize": 0, // Position quantity (base coin)
      "positionType": "", // Position type: CROSSED (full position); ISOLATED (warehouse by warehouse)
      "profitId": 0, // Take profit and stop loss id
      "realizedProfit": 0, // Realized profit and loss
      "symbol": "", // trading pair
      "triggerPriceType": "", // Trigger price type 1. Index price 2: Mark price (reasonable price); 3: Latest price
      "triggerProfitPrice": 0, // Take profit trigger price
      "triggerStopPrice": 0, // Stop loss trigger price
      "welfareAccount": true
    }
  ],
  "returnCode": 0
}
```
