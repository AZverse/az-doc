---
title: "修改止盈止损"
sidebar_position: 12
sidebar_label: "修改止盈止损"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/update-profit-stop`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| profitId | `integer` | true | N/A | 止盈止损id |  |
| triggerProfitPrice | `number` | false | N/A | 止盈触发价s |  |
| triggerStopPrice | `number` | false | N/A | 止损触发价 |  |
| triggerPriceType | `string` | false | N/A | 触发价格类型：INDEX_PRICE(指数价格)；MARK_PRICE(标记价格)；LATEST_PRICE(最新价格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| origQty | `number` | false | N/A | 数量（base 币） |  |
| closeType | `string` | false | N/A | 平仓类型：FIXED(固定);ALL(全部) | FIXED;ALL |
| profitDelegateOrderType | `string` | false | N/A | 止盈委托订单类型：LIMIT(限价);MARKET(市价) | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | 止盈委托有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | 止盈委托委托价格 |  |
| stopDelegateOrderType | `string` | false | N/A | 止损委托订单类型：LIMIT(限价);MARKET(市价) | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | 止损委托有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | 止损委托价格 |  |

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
