---
title: "Get Margin Call Information"
sidebar_position: 18
sidebar_label: "Get Margin Call Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position/break-list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair (see the margin call of all trading pairs if don't pass parameters) |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/az/future/user/v1/position/break-list");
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
  "result": [
    {
      "breakPrice": 0,    //Margin call price. 0 means no margin call
      "calMarkPrice": 0,  //Mark price
      "contractType": "", //Futures type: PERPETUAL;PREDICT
      "entryPrice": 0,    //Open position average price
      "isolatedMargin": 0,//Isolated Margin
      "leverage": 0,      //Leverage
      "positionSide": "", //Position side:LONG;SHORT
      "positionSize": 0,  //Position quantity (base coin)
      "positionType": "", //Position type:CROSSED;ISOLATED
      "symbol": ""        //Symbol
    }
  ],
  "returnCode": 0
}
```
