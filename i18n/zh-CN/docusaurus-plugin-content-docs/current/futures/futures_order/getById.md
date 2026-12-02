---
title: "根据id查询订单"
sidebar_position: 4
sidebar_label: "根据id查询订单"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/detail`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | true | N/A | 订单id |  |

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
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
      "orderId": "554854882113899648", //订单id
      "symbol": "btc_usdt",            //交易对
      "orderType": "LIMIT",            //订单类型
      "orderSide": "BUY",              //买卖方向
      "positionSide": "LONG",          //持仓方向
      "positionType": "CROSSED",       //仓位类型
      "timeInForce": "GTC",            //有效类型
      "closePosition": false,          //是否条件全平仓
      "price": "26972.9",              //委托价格
      "origQty": "4",                  //数量（币）
      "executedQty": "0",              //已成交数量（币）
      "marginFrozen": "0.539458",      //占用保证金
      "sourceType": "DEFAULT",         //来源类型
      "forceClose": false,             //是否是强平订单
      "leverage": 20,                  //下单时杠杠
      "state": "NEW",                  //订单状态 NEW：新建订单（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤销；FILLED：全部成交；CANCELED：已撤销；REJECTED：下单失败；EXPIRED：已过期
      "createdTime": 1761989712601,    //创建时间
      "updatedTime": 1761989712656,    //更新时间
      "markPrice": "110037.1",         //订单上的标记价格
      "profit": false                  //是否触发止盈止损订单
  }
}
```
