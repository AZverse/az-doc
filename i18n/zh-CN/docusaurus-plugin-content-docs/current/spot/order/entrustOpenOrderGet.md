---
title: "委托当前挂单查询"
sidebar_position: 17
sidebar_label: "委托当前挂单查询"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/entrust-order/open`</span>

#### **限流规则**
10/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对，不传代表所有 |  |
| bizType | `string` | false |  | 业务类型 SPOT-现货 |  |
| side | `string` | false |  | BUY-买,SELL-卖 |  |
| type | `string` | false |  | 委托类型，仅限 ENTRUST_PROFIT, ENTRUST_TRACK |  |
| limit | `number` | false | 1000 | 限制数量 | 1，1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [      //字段信息参考委托单笔获取接口
    {
      "id": "6216559590087220004",
      "clientOrderId": "16559590087220001",
      "accountId": 123456,
      "userId": "123456",
      "symbolId": 1001,
      "symbol": "BTC_USDT",
      "side": "1",
      "type": "3",
      "timeInForce": "1",
      "bizType": "1",
      "price": "40000",
      "quantity": "2",
      "quoteQty": "48000",
      "triggerPrice": "41000",
      "currentPrice": "40500",
      "activePrice": "40000",
      "turnRate": "2",
      "priceDiff": "2",
      "extremePrice": "40000",
      "closed": false,
      "closedTime": 1655971400834,
      "state": "1",
      "activeState": "0",
      "triggerTime": 0,
      "triggerState": "0",
      "rejectReason": "string",
      "ip": "127.0.0.1",
      "createdTime": 1655958915583,
      "updatedTime": 1655958915583
    }
  ]
}
```
