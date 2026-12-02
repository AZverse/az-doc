---
title: "成交查询"
sidebar_position: 1
sidebar_label: "成交查询"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/trade`</span>

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对，不传代表所有 |  |
| bizType | `string` | false |  | 业务类型  SPOT-现货, PREDICTION-预测市场 |  |
| orderSide | `string` | false |  | BUY-买,SELL-卖 |  |
| orderType | `string` | false |  | 订单类型   LIMIT-限价, MARKET-市价 |  |
| orderId | `number` | false |  | 订单号 |  |
| fromId | `number` | false |  | 分页起始ID |  |
| direction | `string` | false |  | 查询方向:PREV, NEXT |  |
| limit | `number` | false | 20 | 限制数量,最大100 |  |
| startTime | `number` | false |  | 开始时间 eg:1657682804112 |  |
| endTime | `number` | false |  | 结束时间 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,
    "hasNext": true,
    "items": [
      {
        "symbol": "BTC_USDT",               //交易对
        "tradeId": "6316559590087222001",   //成交单号
        "orderId": "6216559590087220004",   //订单号
        "orderSide": "BUY",                 //订单方向
        "orderType": "LIMIT",               //订单类型
        "bizType": "SPOT",                  //业务类型
        "time": 1655958915583,              //成交时间
        "price": "40000",                   //成交价格
        "quantity": "1.2",                  //成交数量
        "quoteQty": "48000",                //成交金额
        "baseCurrency": "BTC",              //标的币种类型
        "quoteCurrency": "USDT",            //报价币种类型
        "fee": "0.5",                       //手续费资产金额
        "feeCurrency": "USDT",              //手续费资产类型
        "takerMaker": "taker",              //takerMaker
        "symbolType": "normal",             //交易对类型
        "rfq": false,                       //是否RFQ成交
        "deductType": "COUPON",             //手续费抵扣类型：COUPON-抵扣券, PLATFORM_CURRENCY-平台币, null-无
        "deductFee": "0.1",                 //抵扣的手续费
        "couponAmount": "0.1",              //抵扣券使用额度
        "couponCurrency": "USDT"            //抵扣券币种
      }
    ]
  }
}
```
