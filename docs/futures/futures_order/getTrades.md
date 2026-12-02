---
title: "See Transaction Details"
sidebar_position: 1.1
sidebar_label: "See Transaction Details"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/trade-list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | Order ID |  |
| symbol | `string` | false | N/A | Trading pair |  |
| startTime | `integer` | false | N/A | start time |  |
| endTime | `integer` | false | N/A | end time |  |
| fromId | `string` | false |  | Start ID, e.g. 6216559590087220004 |  |
| direction | `string` | false | NEXT | query direction | query direction:PREV, NEXT |
| size | `int` | false | 10 | Limit number, max 100 | 1<=limit<=100 |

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
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "hasPrev": false,
        "hasNext": false,
        "items": [
            {
                "id": "123",                     //Id
                "orderId": "551497070209712960", //Order Id
                "execId": "551497070368784451",  //Execution Id
                "symbol": "btc_usdt",            //Symbol
                "quantity": "4",                 //Volume (base)
                "price": "108460.5",             //Price
                "fee": "0.02603052",             //Fee
                "feeCoin": "usdt",               //Currency of fee
                "timestamp": 1761189147896,      //Timestamp
                "takerMaker": "TAKER",           
                "orderSide": "BUY",              //Order Size
                "positionSide": "LONG",          //Position Size
                "oppositeUserId": "372676",      //Opposite User Id
                "oppositeOrderId": "55149707"    //Opposite Order Id
            }
        ]
  }
}
```
