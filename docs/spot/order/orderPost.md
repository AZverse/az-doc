---
title: "Submit order"
sidebar_position: 2
sidebar_label: "Submit order"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/order`</span>

#### **Remark**
Create a BUY order based on market price, quantity must be null, quoteQty required; Create a SELL order based on market price, quoteQty must be null, quantity required.  
#### **Limit Flow Rules**
20/s/apikey

#### Parameters

| Parameter     | Type | Mandatory | Default | Description                                                                                                | Ranges |
|---------------| --- | --- | --- |------------------------------------------------------------------------------------------------------------| --- |
| symbol        | `string` | true |  |                                                                                                            |  |
| clientOrderId | `string` | false |  | Pattern: ^[a-zA-Z0-9_]{4,32}$                                                                              |  |
| side          | `string` | true |  | BUY,SELL                                                                                                   |  |
| type          | `string` | true |  | order type:LIMIT,MARKET                                                                                    |  |
| timeInForce   | `string` | true |  | effective way:GTC, FOK, IOC, GTX, GTX_SELF_CANCEL                                                          |  |
| bizType       | `string` | true |  | SPOT, PREDICTION                                                                                           |  |
| price         | `number` | false |  | price. Required if it is the LIMIT price; blank if it is the MARKET price                                  |  |
| quantity      | `number` | false |  | quantity. Required if it is the LIMIT price or the order is placed at the market price by quantity         |  |
| quoteQty      | `number` | false |  | amount. Required if it is the LIMIT price or the order is the market price when placing an order by amount |  |
| outcome       | `number` | false |  | outcome. Required if it is the PREDICTION bizType; [1=YES;2=NO]                                            |  |
| slippage      | `number` | false |  | RFQ slippage. Example: 0.01                                                                                |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "orderId": "6216559590087220004",       // order id
    "clientOrderId": "16559590087220001"    // client order id
  }
}
```
