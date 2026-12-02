---
title: "委託當前掛單查詢"
sidebar_position: 17
sidebar_label: "委託當前掛單查詢"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/entrust-order/open`</span>

#### **限流規則**
10/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易對，不傳代表所有 |  |
| bizType | `string` | false |  | 業務類型 SPOT-現貨 |  |
| side | `string` | false |  | BUY-買,SELL-賣 |  |
| type | `string` | false |  | 委託類型，僅限 ENTRUST_PROFIT, ENTRUST_TRACK |  |
| limit | `number` | false | 1000 | 限制數量 | 1，1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [      //字段信息參考委託單筆獲取接口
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
