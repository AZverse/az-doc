---
title: "创建计划委托"
sidebar_position: 1
sidebar_label: "创建计划委托"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/create-plan`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `string` | false | N/A | 自定义订单id |  |
| symbol | `string` | true |  | 交易对 |  |
| orderSide | `string` | true | N/A | 买卖方向：BUY;SELL | BUY;SELL |
| entrustType | `string` | true | N/A | 委托类型：TAKE_PROFIT(止盈限价单)；STOP(止损限价单)；TAKE_PROFIT_MARKET（止盈市价单）；STOP_MARKET（止损市价单）；TRAILING_STOP_MARKET（跟踪止损单） | TAKE_PROFIT;STOP;TAKE_PROFIT_MARKET;STOP_MARKET;TRAILING_STOP_MARKET |
| origQty | `number` | true | N/A | 数量（base 币） |  |
| price | `number` | false | N/A | 价格 |  |
| stopPrice | `number` | false | N/A | 触发价 |  |
| timeInForce | `string` | true | N/A | 有效方式：GTC;IOC;FOK;GTX;GTX_SELF_CANCEL, 市价委托只支持IOC | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| triggerPriceType | `string` | true | N/A | 触发价格类型：INDEX_PRICE(指数价格)；MARK_PRICE(标记价格)；LATEST_PRICE(最新价格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| positionSide | `string` | true | N/A | 仓位方向：LONG;SHORT | LONG;SHORT |
| positionType | `string` | false | N/A | 仓位模式：CROSSED(全仓);ISOLATED(逐仓) | CROSSED;ISOLATED |
| marketOrderLevel | `integer` | false | N/A | 市价最优档：1=对手价；当前价；5，10，15挡 |  |
| clientMedia | `string` | false | N/A | 客户端媒体 |  |
| clientMediaChannel | `string` | false | N/A | 客户端媒体渠道 |  |
| delegateTriggerPriceType | `string` | false | N/A | 止盈止损触发价格类型：INDEX_PRICE(指数价格)；MARK_PRICE(标记价格)；LATEST_PRICE(最新价格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| triggerProfitPrice | `number` | false | N/A | 止盈触发价 |  |
| triggerStopPrice | `number` | false | N/A | 止损触发价 |  |
| profitDelegateOrderType | `string` | false | N/A | 止盈委托订单类型：LIMIT(限价);MARKET(市价) | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | 止盈委托有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | 止盈委托委托价格 |  |
| stopDelegateOrderType | `string` | false | N/A | 止损委托订单类型：LIMIT(限价);MARKET(市价) | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | 止损委托有效方式：GTC;FOK;IOC;GTX;GTX_SELF_CANCEL | GTC;FOK;IOC;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | 止损委托价格 |  |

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
