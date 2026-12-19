---
title: "创建计划反手"
sidebar_position: 20
sidebar_label: "创建计划反手"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/entrust/create-reverse-plan`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易对 |  |
| orderSide | `string` | true | N/A | 买卖方向：BUY;SELL | BUY;SELL |
| origQty | `number` | true | N/A | 数量（base 币） |  |
| price | `number` | false | N/A | 价格 |  |
| stopPrice | `number` | false | N/A | 触发价 |  |
| positionSide | `string` | false | N/A | 仓位方向：LONG;SHORT；双向持仓账户必填，单向持仓账户可不传 | LONG;SHORT |
| positionType | `string` | false | N/A | 仓位模式：CROSSED(全仓);ISOLATED(逐仓) | CROSSED;ISOLATED |
| timeInForce | `string` | false | IOC | 有效方式：GTC;IOC;FOK;GTX;GTX_SELF_CANCEL | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| triggerPriceType | `string` | true | N/A | 触发价格类型：INDEX_PRICE(指数价格)；MARK_PRICE(标记价格)；LATEST_PRICE(最新价格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| expireTime | `integer` | false | N/A | 过期时间 |  |
| clientOrderId | `string` | false | N/A | 客户端ID |  |
| clientMedia | `string` | false | N/A | 客户端媒体 |  |
| clientMediaChannel | `string` | false | N/A | 客户端媒体渠道 |  |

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
