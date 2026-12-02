---
title: "Query current entrust open orders"
sidebar_position: 17
sidebar_label: "Query current entrust open orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/entrust-order/open`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | Trading pair, if not filled in, represents all |  |
| bizType | `string` | false |  | SPOT |  |
| side | `string` | false |  | BUY,SELL |  |
| type | `string` | false |  | entrust order type, only ENTRUST_PROFIT, ENTRUST_TRACK |  |
| limit | `number` | false | 1000 | Limit number | 1，1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [      //For field information, refer to the Get single entrust order interface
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
