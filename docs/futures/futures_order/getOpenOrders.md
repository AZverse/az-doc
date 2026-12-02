---
title: "See Open Orders (maker)"
sidebar_position: 9
sidebar_label: "See Open Orders (maker)"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/open-orders`</span>

#### **Note**

For Market Makers Only

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | symbol |  |
| size | `integer` | false | 20 | page size |  |
| fromId | `integer` | false | N/A |  |  |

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
              "orderId": "555841481206904320",   //Order id
              "clientOrderId": "123",            //Client Order Id
              "symbol": "btc_usdt",              //Trading pair
              "state": "NEW",                    //Order State NEW,PLACED,PARTIALLY_FILLED
              "contractSize": 0.000100000000,    //Contract size
              "orderType": "LIMIT",              //Order type
              "orderSide": "BUY",                //Order side
              "positionSide": "LONG",            //Position side
              "positionType": "CROSSED",         //Position type
              "timeInForce": "GTC",              //Valid type
              "price": "90000",                  //Order price
              "origQty": "10000",                //Quantity (base)
              "avgPrice": null,                  //Average Price
              "executedQty": "0",                //Volume (base)
              "marginFrozen": "4554",            //Occupied margin
              "leverage": 20,                    //Leverage
              "openPrice": null,
              "closeProfit": "0",                
              "createdTime": 1762224936156,
              "updatedTime": 1762224936227,
              "markPrice": "106524.9"            //Mark Price
      }
    ]
  },
  "returnCode": 0
}
```
