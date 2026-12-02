---
title: "查询当前挂单"
sidebar_position: 8
sidebar_label: "查询当前挂单"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/open-order`</span>

#### **限流规则**
10/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对，不传代表所有 |  |
| bizType | `string` | false |  | 业务类型  SPOT-现货, PREDICTION-预测市场 |  |
| side | `string` | false |  | BUY-买,SELL-卖 |  |
| limit | `number` | false | 1000 | 限制数量 | 1，1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [      //字段信息参考单笔订单获取接口
    {
      "symbol": "BTC_USDT",
      "orderId": "6216559590087220004",
      "clientOrderId": "16559590087220001",
      "rfq": false,
      "baseCurrency": "string",
      "quoteCurrency": "string",
      "side": "BUY",
      "type": "LIMIT",
      "timeInForce": "GTC",
      "price": "40000",
      "origQty": "2",
      "origQuoteQty": "48000",
      "executedQty": "1.2",
      "leavingQty": "string",
      "tradeBase": "2",
      "tradeQuote": "48000",
      "avgPrice": "42350",
      "fee": "string",
      "feeCurrency": "string",
      "nftId": "string",
      "symbolType": "normal",
      "origRestFee": "string",
      "origFeeCurrency": "string",
      "platFormCurrencyFee": "string",
      "platFormCurrency": "string",
      "couponAmount": "string",
      "couponCurrency": "string",
      "couponDeductFee": "string",
      "closed": false,
      "state": "NEW",
      "time": 1655958915583,
      "ip": "127.0.0.1",
      "updatedTime": 1655958915583
    }
  ]
}
```
