---
title: "查询计划委托"
sidebar_position: 4
sidebar_label: "查询计划委托"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/plan-list`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对（不传时撤销所有交易对） |  |
| page | `integer` | false | 1 | 页码 |  |
| size | `integer` | false | 10 | 单页数 |  |
| startTime | `integer` | false | N/A | 开始时间 |  |
| endTime | `integer` | false | N/A | 结束时间 |  |
| state | `string` | true | N/A | 委托状态 NOT_TRIGGERED：新建委托（未触发）；TRIGGERING：触发中；TRIGGERED：已触发；USER_REVOCATION：用户撤销；PLATFORM_REVOCATION：平台撤销（拒绝）；EXPIRED：已过期；UNFINISHED：未完成；HISTORY：（历史） | NOT_TRIGGERED;TRIGGERING;TRIGGERED;USER_REVOCATION;PLATFORM_REVOCATION;EXPIRED;UNFINISHED;HISTORY |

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
    "items": [
      {
        "clientOrderId": "", //自定义订单id
        "closePosition": false, //是否触发全平
        "createdTime": 0, //创建时间
        "entrustId": 0, //委托id
        "entrustType": "", //委托类型
        "marketOrderLevel": 0, //市价最优档
        "orderSide": "", //买卖方向
        "ordinary": true,
        "origQty": 0, //数量（base 币）
        "positionSide": "", //持仓方向
        "price": 0, //订单价格
        "state": "", //订单状态 NOT_TRIGGERED：新建委托（未触发）；TRIGGERING：触发中；TRIGGERED：已触发；USER_REVOCATION：用户撤销；PLATFORM_REVOCATION：平台撤销（拒绝）；EXPIRED：已过期
        "stopPrice": 0, //触发价格
        "symbol": "", //交易对
        "timeInForce": "", //有效方式
        "triggerPriceType": "", //触发价格类型
        "updatedTime": 0, //更新时间
        "executedQty": 0, //实际成交数量（base 币）
        "avgPrice": 0, //实际成交均价
        "delegateTriggerPriceType": "", //止盈止损触发价格类型
        "triggerProfitPrice": 0, //止盈触发价
        "triggerStopPrice": 0, //止损触发价
        "profitDelegateOrderType": "", //止盈委托订单类型
        "profitDelegateTimeInForce": "", //止盈委托有效方式
        "profitDelegatePrice": 0, //止盈委托委托价格
        "stopDelegateOrderType": "", //止损委托订单类型
        "stopDelegateTimeInForce": "", //止损委托有效方式
        "stopDelegatePrice": 0, //止损委托价格
        "reverseOpenExecutedQty": 0, //反手开仓实际成交数量（base 币）
        "reverseOpenAvgPrice": 0, //反手开仓实际成交均价
        "reverseOrderId": 0, //反手订单id
        "reverseOpenOrderId": 0 //反手开仓订单id
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
