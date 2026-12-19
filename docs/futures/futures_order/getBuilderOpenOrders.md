---
title: "See Builder Open Orders"
sidebar_position: 11
sidebar_label: "See Builder Open Orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/builder/order/open-list`</span>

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
          "orderId": "587874928073152192", //Order id
          "address": "0x1234...abcd",      //User wallet address
          "symbol": "atom_usdt",           //Trading pair
          "orderSide": "BUY",              //Order side
          "orderType": "LIMIT",            //Order type
          "price": "4.92",                 //Order price
          "origQty": "1000",               //Quantity (base)
          "avgPrice": "4.92",              //Average Price
          "executedQty": "167",            //Volume (base)
          "marginFrozen": "412.05",        //Occupied margin
          "state": "PARTIALLY_FILLED",     //Order State NEW,PLACED,PARTIALLY_FILLED
          "positionSide": "LONG",          //Position side
          "positionType": "CROSSED",       //Position type
          "timeInForce": "GTC",            //Valid type
          "closePosition": false,
          "forceClose": false,
          "leverage": 10,
          "openPrice": null,               //Open price (calculated from the average close price)
          "closeProfit": "0",              //Realized PnL of closing
          "fee": "0.082164",
          "builderFee": "0.0246492",
          "createdTime": 1769862305040,
          "updatedTime": 1769865002542
      }
    ]
  },
  "returnCode": 0
}
```
