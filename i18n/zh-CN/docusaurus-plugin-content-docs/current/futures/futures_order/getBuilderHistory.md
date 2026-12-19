---
title: "查询Builder历史订单"
sidebar_position: 10
sidebar_label: "查询Builder历史订单"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/builder/order/list-history`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| address | `string` | false | N/A | 用户钱包地址（不传则查询该 builder 下所有用户） |  |
| direction | `string` | false | NEXT | 方向（PREV:上一页；NEXT:下一页） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 每页数量 | 1-50 |
| startTime | `integer` | false | N/A | 起始时间 |  |
| endTime | `integer` | false | N/A | 结束时间 |  |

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
          "orderId": "588227439032729152",  //订单id
          "address": "0x1234...abcd",               //用户钱包地址
          "clientOrderId": "o_2017927366688374785",
          "symbol": "mathbb_usdt",          //交易对
          "orderSide": "SELL",              //买卖方向
          "orderType": "LIMIT",             //订单类型
          "price": "2.0283",                //委托价格
          "origQty": "494",                 //数量（币）
          "avgPrice": "2.0284",             //实际成交均价
          "executedQty": "494",             //已成交数量（币）
          "marginFrozen": "0",              //占用保证金
          "state": "FILLED",                //订单状态 NEW：新建订单（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤销；FILLED：全部成交；CANCELED：已撤销；REJECTED：下单失败；EXPIRED：已过期
          "positionSide": "SHORT",          //持仓方向
          "positionType": "CROSSED",        //仓位类型
          "timeInForce": "GTC",             //有效类型
          "closePosition": false,           //是否条件全平仓
          "forceClose": false,              //是否是强平订单
          "leverage": 1,
          "openPrice": "2.0283",                    //开仓价格（根据平仓均价计算）
          "closeProfit": "0",                       //平仓盈亏
          "fee": "0.00230466",              //手续费
          "builderFee": "0.0006914",        //builder手续费
          "createdTime": 1769946350202,
          "updatedTime": 1769946350254
      }
    ]
  },
  "returnCode": 0
}
```
