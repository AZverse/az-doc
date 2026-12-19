---
title: "根据id查询订单"
sidebar_position: 4
sidebar_label: "根据id查询订单"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/trade/v1/order/detail`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | 订单id（orderId 与 clientOrderId 传其一；同时传入时以 orderId 为准） |  |
| clientOrderId | `string` | false | N/A | 自定义订单id（orderId 与 clientOrderId 传其一） |  |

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
      "clientOrderId": "abc123",       //自定义订单id
      "symbol": "btc_usdt",            //交易对
      "orderType": "LIMIT",            //订单类型
      "orderSide": "BUY",              //买卖方向
      "positionSide": "LONG",          //持仓方向
      "positionType": "CROSSED",       //仓位类型
      "timeInForce": "GTC",            //有效类型
      "reduceOnly": false,             //只减仓
      "positionMode": 0,               //下单时的持仓模式：0 双向；1 单向
      "closePosition": false,          //是否条件全平仓
      "price": "26972.9",              //委托价格
      "origQty": "4",                  //数量（币）
      "avgPrice": null,                //成交均价
      "executedQty": "0",              //已成交数量（币）
      "marginFrozen": "0.539458",      //占用保证金
      "sourceType": "DEFAULT",         //来源类型
      "forceClose": false,             //是否是强平订单
      "leverage": 20,                  //下单时杠杠
      "openPrice": null,               //开仓价格（根据平仓均价计算）
      "closeProfit": "0",              //平仓盈亏
      "bonusDeduct": "0",              //平仓亏损中由体验金承担的合计（不含手续费）；无抵扣为 0
      "voucherId": null,               //体验券ID；普通订单为 null
      "remark": null,                  //备注
      "sourceId": null,                //条件触发id
      "triggerPriceType": null,        //触发价格类型：INDEX_PRICE;MARK_PRICE;LATEST_PRICE
      "triggerProfitPrice": null,      //止盈触发价
      "triggerStopPrice": null,        //止损触发价
      "profitDelegateOrderType": null, //止盈委托订单类型：LIMIT;MARKET
      "profitDelegateTimeInForce": null, //止盈委托有效方式
      "profitDelegatePrice": null,     //止盈委托价格
      "stopDelegateOrderType": null,   //止损委托订单类型：LIMIT;MARKET
      "stopDelegateTimeInForce": null, //止损委托有效方式
      "stopDelegatePrice": null,       //止损委托价格
      "cancelReason": null,            //撤单原因；空表示未知（历史订单）
      "state": "NEW",                  //订单状态 NEW：新建订单（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤销；FILLED：全部成交；CANCELED：已撤销；REJECTED：下单失败；EXPIRED：已过期
      "createdTime": 1761989712601,    //创建时间
      "updatedTime": 1761989712656,    //更新时间
      "markPrice": "110037.1",         //订单上的标记价格
      "profit": false                  //是否触发止盈止损订单
  }
}
```
