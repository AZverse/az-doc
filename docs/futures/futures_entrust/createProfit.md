---
title: "Create Stop Limit"
sidebar_position: 7
sidebar_label: "Create Stop Limit"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/create-profit`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |
| positionSide | `string` | true | N/A | Position side:LONG;SHORT | LONG;SHORT |
| origQty | `number` | false | N/A | Quantity (base coin) |  |
| triggerPriceType | `string` | false | N/A | Trigger price type:INDEX_PRICE(Index price)；MARK_PRICE(Mark price)；LATEST_PRICE(latest price) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| triggerProfitPrice | `number` | false | N/A | TP trigger price |  |
| triggerStopPrice | `number` | false | N/A | SL trigger price |  |
| closeType | `string` | false | N/A | Close type:FIXED(Fixed);ALL(All) | FIXED;ALL |
| profitDelegateOrderType | `string` | false | N/A | TP delegate order type:LIMIT;MARKET | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | TP delegate time in force:GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | TP delegate price |  |
| stopDelegateOrderType | `string` | false | N/A | SL delegate order type:LIMIT;MARKET | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | SL delegate time in force:GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | SL delegate price |  |
| expireTime | `integer` | false | N/A | Expiration time |  |
| clientOrderId | `string` | false | N/A | Client order ID |  |
| clientMedia | `string` | false | N/A | Client media |  |
| clientMediaChannel | `string` | false | N/A | Client media channel |  |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getKLine?market=btc_usdt&type=1min&since=0");
	System.out.println(text);
}
```

```
{
    "error": {
    "code": "",
    "msg": ""
    },
    "msgInfo": "",
    "result": {},
    "returnCode": 0
}
title: Response
language: json
```
