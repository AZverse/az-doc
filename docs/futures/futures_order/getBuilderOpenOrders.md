---
title: "See Builder Open Orders"
sidebar_position: 11
sidebar_label: "See Builder Open Orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/builder/order/open-list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| address | `string` | true | N/A | User Wallet Address |  |
| direction | `string` | false | NEXT | Direction（PREV:Previous page；NEXT:Next page） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | Limit |  |
| startTime | `integer` | false | N/A | Start time |  |
| endTime | `integer` | false | N/A | End time |  |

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
    "total": 7,
    "size": 7,
    "content": [
      {
          "orderId": "587874928073152192", //Order id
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
