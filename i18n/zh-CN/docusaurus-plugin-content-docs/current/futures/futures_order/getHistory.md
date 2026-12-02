---
title: "查询历史订单"
sidebar_position: 1.1
sidebar_label: "查询历史订单"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/list-history`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对 |  |
| direction | `string` | false | NEXT | 方向（PREV:上一页；NEXT:下一页） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 条数 |  |
| startTime | `integer` | false | N/A | 起始时间 |  |
| endTime | `integer` | false | N/A | 结束时间 |  |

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
    "hasNext": false,                     //是否有下一页
    "hasPrev": false,                     //是否有上一页
    "items": [ 
      {
          "orderId": "554845056780618880", //订单id
          "symbol": "btc_usdt",        //交易对
          "orderType": "LIMIT",        //订单类型
          "orderSide": "BUY",          //买卖方向
          "positionSide": "LONG",      //持仓方向
          "positionType": "CROSSED",   //仓位类型
          "timeInForce": "GTC",        //有效类型
          "closePosition": false,      //是否条件全平仓
          "price": "26972.9",          //委托价格
          "origQty": "4",              //数量（币）
          "executedQty": "0",          //已成交数量（币）
          "marginFrozen": "0.539458",  //占用保证金
          "sourceType": "DEFAULT",     //来源类型
          "forceClose": false,         //是否是强平订单
          "leverage": 20,
          "state": "NEW",              //订单状态 NEW：新建订单（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤销；FILLED：全部成交；CANCELED：已撤销；REJECTED：下单失败；EXPIRED：已过期
          "createdTime": 1761987370059,//创建时间
          "updatedTime": 1761987370106,
          "markPrice": "110181.6",     //订单上的标记价格
          "profit": false              //是否触发止盈止损订单
      }
    ]
  },
  "returnCode": 0
}
```
