---
title: "Alter Stop Limit"
sidebar_position: 12
sidebar_label: "Alter Stop Limit"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/update-profit-stop`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| profitId | `integer` | true | N/A | Stop limit ID |  |
| triggerProfitPrice | `number` | false | N/A | TP trigger price |  |
| triggerStopPrice | `number` | false | N/A | SL trigger price |  |
| triggerPriceType | `string` | false | N/A | Trigger price type:INDEX_PRICE(Index price)；MARK_PRICE(Mark price)；LATEST_PRICE(latest price) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| origQty | `number` | false | N/A | Quantity (base coin) |  |
| closeType | `string` | false | N/A | Close type:FIXED(Fixed);ALL(All) | FIXED;ALL |
| profitDelegateOrderType | `string` | false | N/A | TP delegate order type:LIMIT;MARKET | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | TP delegate time in force:GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | TP delegate price |  |
| stopDelegateOrderType | `string` | false | N/A | SL delegate order type:LIMIT;MARKET | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | SL delegate time in force:GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | SL delegate price |  |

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
