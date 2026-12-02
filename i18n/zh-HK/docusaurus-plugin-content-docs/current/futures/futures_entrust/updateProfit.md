---
title: "修改止盈止損"
sidebar_position: 12
sidebar_label: "修改止盈止損"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/update-profit-stop`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| profitId | `integer` | true | N/A | 止盈止損id |  |
| triggerProfitPrice | `number` | false | N/A | 止盈觸發價s |  |
| triggerStopPrice | `number` | false | N/A | 止損觸發價 |  |
| triggerPriceType | `string` | false | N/A | 觸發價格類型：INDEX_PRICE(指數價格)；MARK_PRICE(標記價格)；LATEST_PRICE(最新價格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| origQty | `number` | false | N/A | 數量（base 幣） |  |
| closeType | `string` | false | N/A | 平倉類型：FIXED(固定);ALL(全部) | FIXED;ALL |
| profitDelegateOrderType | `string` | false | N/A | 止盈委託訂單類型：LIMIT(限價);MARKET(市價) | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | 止盈委託有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | 止盈委託委託價格 |  |
| stopDelegateOrderType | `string` | false | N/A | 止損委託訂單類型：LIMIT(限價);MARKET(市價) | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | 止損委託有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | 止損委託價格 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {},
  "returnCode": 0
}
```
