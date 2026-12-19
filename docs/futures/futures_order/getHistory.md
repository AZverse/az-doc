---
title: "See Order History"
sidebar_position: 1.1
sidebar_label: "See Order History"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/trade/v1/order/list-history`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pairs (queries all trading pairs if not passed) |  |
| forceClose | `boolean` | false | false | Whether to query liquidation orders (liquidation orders are not returned when false) |  |
| orderSide | `integer` | false | N/A | Order side: 1 BUY; 2 SELL | 1;2 |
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
          "orderId": "554845056780618880", //Order ID
          "symbol": "btc_usdt",        //Trading pair
          "orderType": "LIMIT",        //Order type
          "orderSide": "BUY",          //Order side
          "positionSide": "LONG",      //Position side
          "positionType": "CROSSED",   //Position type
          "timeInForce": "GTC",        //Valid type
          "closePosition": false,      //Whether to close all when order condition is triggered
          "price": "26972.9",          //Order price
          "origQty": "4",              //Quantity (base)
          "executedQty": "0",          //Volume (base)
          "marginFrozen": "0.539458",  //Occupied margin
          "sourceType": "DEFAULT",     //Source type
          "forceClose": false,         //Is it a liquidation order
          "leverage": 20,
          "state": "NEW",              //Order state:NEW：New order (unfilled);PARTIALLY_FILLED:Partial deal;PARTIALLY_CANCELED:Partial revocation;FILLED:Filled;CANCELED:Cancled;REJECTED:Order failed;EXPIRED：Expired
          "createdTime": 1761987370059,//Creat time
          "updatedTime": 1761987370106,
          "markPrice": "110181.6",     //Mark Price
          "profit": false              //Is Take-Profit/Stop-Loss Order Triggered
      }
    ]
  },
  "returnCode": 0
}
```
