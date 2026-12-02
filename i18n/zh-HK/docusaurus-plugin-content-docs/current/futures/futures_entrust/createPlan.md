---
title: "創建計劃委託"
sidebar_position: 1
sidebar_label: "創建計劃委託"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/create-plan`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `string` | false | N/A | 自定義訂單id |  |
| symbol | `string` | true |  | 交易對 |  |
| orderSide | `string` | true | N/A | 買賣方向：BUY;SELL | BUY;SELL |
| entrustType | `string` | true | N/A | 委託類型：TAKE_PROFIT(止盈限價單)；STOP(止損限價單)；TAKE_PROFIT_MARKET（止盈市價單）；STOP_MARKET（止損市價單）；TRAILING_STOP_MARKET（跟蹤止損單） | TAKE_PROFIT;STOP;TAKE_PROFIT_MARKET;STOP_MARKET;TRAILING_STOP_MARKET |
| origQty | `number` | true | N/A | 數量（base 幣） |  |
| price | `number` | false | N/A | 價格 |  |
| stopPrice | `number` | false | N/A | 觸發價 |  |
| timeInForce | `string` | true | N/A | 有效方式：GTC;IOC;FOK;GTX;GTX_SELF_CANCEL, 市價委託只支持IOC | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| triggerPriceType | `string` | true | N/A | 觸發價格類型：INDEX_PRICE(指數價格)；MARK_PRICE(標記價格)；LATEST_PRICE(最新價格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| positionSide | `string` | true | N/A | 倉位方向：LONG;SHORT | LONG;SHORT |
| positionType | `string` | false | N/A | 倉位模式：CROSSED(全倉);ISOLATED(逐倉) | CROSSED;ISOLATED |
| marketOrderLevel | `integer` | false | N/A | 市價最優檔：1=對手價；當前價；5，10，15擋 |  |
| clientMedia | `string` | false | N/A | 客戶端媒體 |  |
| clientMediaChannel | `string` | false | N/A | 客戶端媒體渠道 |  |
| delegateTriggerPriceType | `string` | false | N/A | 止盈止損觸發價格類型：INDEX_PRICE(指數價格)；MARK_PRICE(標記價格)；LATEST_PRICE(最新價格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| triggerProfitPrice | `number` | false | N/A | 止盈觸發價 |  |
| triggerStopPrice | `number` | false | N/A | 止損觸發價 |  |
| profitDelegateOrderType | `string` | false | N/A | 止盈委託訂單類型：LIMIT(限價);MARKET(市價) | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | 止盈委託有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | 止盈委託委託價格 |  |
| stopDelegateOrderType | `string` | false | N/A | 止損委託訂單類型：LIMIT(限價);MARKET(市價) | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | 止損委託有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | 止損委託價格 |  |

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
