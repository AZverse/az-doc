---
title: "Get Position Information"
sidebar_position: 7
sidebar_label: "Get Position Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/position/list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair (see the position information of all trading pairs if don't pass parameters) |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
      "autoMargin": false, //Whether to automatically call margin
      "availableCloseSize": "0", //Available quantity (base coin)
      "closeOrderSize": "0", //Pending order quantity (base coin)
      "entryPrice": "0", //Open position average price
      "isolatedMargin": "0", //Isolated Margin
      "leverage": 0, //Leverage
      "openOrderMarginFrozen": "0", //Occupied open position margin
      "positionSide": "", //Position side
      "positionSize": "0", //Position quantity (base coin)
      "positionType": "", //Position type
      "realizedProfit": "0", //Realized profit and loss
      "contractType": "", //Contract type: PERPETUAL (Perpetual Contract), PREDICT (Predict Contract)
      "markPrice": "0", //Mark price
      "closeProfit": "0", //Closed profit and loss
      "updatedTime": "0", //Update time
      "symbol": "" //Trading pair
    }
  ],
  "returnCode": 0
}
```
