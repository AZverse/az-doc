---
title: "See Builder Order History"
sidebar_position: 10
sidebar_label: "See Builder Order History"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/builder/order/list-history`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| address | `string` | false | N/A | User Wallet Address (all users under the builder if not passed) |  |
| direction | `string` | false | NEXT | Direction（PREV:Previous page；NEXT:Next page） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | Limit | 1-50 |
| startTime | `integer` | false | N/A | Start time |  |
| endTime | `integer` | false | N/A | End time |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "hasNext": false,                     //Is there a next page
    "hasPrev": false,                     //Is there a previous page
    "items": [ 
      {
          "orderId": "588227439032729152",          //Order ID
          "address": "0x1234...abcd",               //User wallet address
          "clientOrderId": "o_2017927366688374785", //client order id
          "symbol": "mathbb_usdt",                  //Trading pair
          "orderSide": "SELL",                      //Order side
          "orderType": "LIMIT",                     //Order type
          "price": "2.0283",                        //Order price
          "origQty": "494",                         //Quantity (base)
          "avgPrice": "2.0284",
          "executedQty": "494",                     //Volume (base)
          "marginFrozen": "0",                      //Occupied margin
          "state": "FILLED",                        //Order state:NEW：New order (unfilled);PARTIALLY_FILLED:Partial deal;PARTIALLY_CANCELED:Partial revocation;FILLED:Filled;CANCELED:Cancled;REJECTED:Order failed;EXPIRED：Expired
          "positionSide": "SHORT",                  //Position side
          "positionType": "CROSSED",                //Position type
          "timeInForce": "GTC",                     //Valid type
          "closePosition": false,                   //Whether to close all when order condition is triggered
          "forceClose": false,                      //Is it a liquidation order
          "leverage": 1,
          "openPrice": "2.0283",                    //Open price (calculated from the average close price)
          "closeProfit": "0",                       //Realized PnL of closing
          "fee": "0.00230466",                      //Fee
          "builderFee": "0.0006914",                //Builder fee
          "createdTime": 1769946350202,
          "updatedTime": 1769946350254
      }
    ]
  },
  "returnCode": 0
}
```
