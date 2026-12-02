---
title: "See Orders"
sidebar_position: 5
sidebar_label: "See Orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `String` | false | N/A | Client order ID |  |
| page | `integer` | false | 1 | Page |  |
| size | `integer` | false | 10 | Quantity of a single page |  |
| startTime | `integer` | false | N/A | Start time |  |
| endTime | `integer` | false | N/A | End time |  |
| state | `string` | false | NEW | Order state: NEW：New order (unfilled);PARTIALLY_FILLED:Partial deal;PARTIALLY_CANCELED:Partial revocation;FILLED:Filled;CANCELED:Cancled;REJECTED:Order failed;EXPIRED：Expired;UNFINISHED:Unfinished;HISTORY:(History) |  |
| symbol | `string` | false | N/A | Trading pair |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getMarketConfig");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "items": [
      {
          "orderId": "554854882113899648", //Order id
          "symbol": "btc_usdt",            //Trading pair
          "orderType": "LIMIT",            //Order type
          "orderSide": "BUY",              //Order side
          "positionSide": "LONG",          //Position side
          "positionType": "CROSSED",       //Position type
          "timeInForce": "GTC",            //Valid type
          "closePosition": false,          //Whether to close all when order condition is triggered
          "price": "26972.9",              //Order price
          "origQty": "4",                  //Quantity (base)
          "executedQty": "0",              //Volume (base)
          "marginFrozen": "0.539458",      //Occupied margin
          "sourceType": "DEFAULT",         //Source type
          "forceClose": false,             //Is it a liquidation order
          "leverage": 20,                  //Leverage
          "state": "NEW",                  //Order state:NEW：New order (unfilled);PARTIALLY_FILLED:Partial deal;PARTIALLY_CANCELED:Partial revocation;FILLED:Filled;CANCELED:Cancled;REJECTED:Order failed;EXPIRED：Expired
          "createdTime": 1761989712601,    //Create time
          "updatedTime": 1761989712656,    //Update time
          "markPrice": "110037.1",         //Mark Price
          "profit": false                  //Is Take-Profit/Stop-Loss Order Triggered
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
