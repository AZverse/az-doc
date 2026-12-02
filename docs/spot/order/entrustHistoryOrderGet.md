---
title: "Query entrust historical orders"
sidebar_position: 18
sidebar_label: "Query entrust historical orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/entrust-order/history`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | Trading pair, if not filled in, represents all |  |
| bizType | `string` | false |  | SPOT |  |
| type | `string` | false |  | entrust order type, only ENTRUST_PROFIT, ENTRUST_TRACK |  |
| side | `string` | false |  | BUY,SELL |  |
| state | `string` | false |  | entrust order state: NEW, TRIGGERED, EXPIRED, CANCELED |  |
| fromId | `number` | false |  | start id |  |
| direction | `string` | false |  | query direction:PREV, NEXT |  |
| limit | `number` | false | 20 | Limit number, max 100 |  |
| startTime | `number` | false |  | eg:1657682804112 |  |
| endTime | `number` | false |  |  |  |
| hiddenCanceled | `bool` | false |  |  |  |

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
    "items": [   //For field information, refer to the Get single entrust order interface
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
