---
title: "委托历史订单查询"
sidebar_position: 18
sidebar_label: "委托历史订单查询"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/entrust-order/history`</span>

#### **限流规则**
10/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对，不传代表所有 |  |
| bizType | `string` | false |  | 业务类型 SPOT-现货 |  |
| type | `string` | false |  | 委托类型，仅限 ENTRUST_PROFIT, ENTRUST_TRACK |  |
| side | `string` | false |  | BUY-买,SELL-卖 |  |
| state | `string` | false |  | 委托订单状态：NEW-新建, TRIGGERED-已触发, EXPIRED-已过期, CANCELED-已撤销 |  |
| fromId | `number` | false |  | 起始ID |  |
| direction | `string` | false |  | 查询方向:PREV, NEXT |  |
| limit | `number` | false | 20 | 限制数量,最大100 |  |
| startTime | `number` | false |  | 开始时间 eg:1657682804112 |  |
| endTime | `number` | false |  | 结束时间 |  |
| hiddenCanceled | `bool` | false |  | 隐藏已取消 |  |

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
    "items": [   //字段信息参考委托单笔获取接口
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
        "closed": true,
        "closedTime": 1655971400834,
        "state": "2",
        "activeState": "1",
        "triggerTime": 1655971400834,
        "triggerState": "1",
        "rejectReason": "string",
        "ip": "127.0.0.1",
        "createdTime": 1655958915583,
        "updatedTime": 1655958915583
      }
    ]
  }
}
```
