---
title: "批量下單"
sidebar_position: 5
sidebar_label: "批量下單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/spot/batch-order`</span>

#### **限流規則**
30/s/apikey

#### 請求參數

| 參數                 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
|--------------------| --- | --- | --- | -- | --- |
| clientBatchId      | `string` | false |  | 客戶端批次號，正則：^[a-zA-Z0-9_]{4,32}$ |  |
| items              | `array` | true |  | 數組，1-100 個 |  |
| item.symbol        | `string` | true |  | 交易對 |  |
| item.clientOrderId | `string` | false |  | 客戶端ID，正則：^[a-zA-Z0-9_]{4,32}$ |  |
| item.side          | `string` | true |  | 訂單方向 BUY-買,SELL-賣 |  |
| item.type          | `string` | true |  | 訂單類型  LIMIT-限價,MARKET-市價 |  |
| item.timeInForce   | `string` | true |  | 有效方式  GTC,IOC,FOK,GTX |  |
| item.bizType       | `string` | true |  | 業務類型  SPOT-現貨, PREDICTION-預測市場 |  |
| item.price         | `number` | false |  | 價格。現價必填; 市價不填 |  |
| item.quantity      | `number` | false |  | 數量。現價必填；市價按數量下單時必填 |  |
| item.quoteQty      | `number` | false |  | 金額。現價不填；市價按金額下單時必填 |  |
| item.outcome       | `number` | false |  | 預測市場結局資產[1=YES;2=NO]（bizType=PREDICTION 必填） |  |
| item.slippage      | `number` | false |  | RFQ 滑點。範例：0.01 |  |

**Request**

```json
{
  "clientBatchId": "51232",
  "items": [
    {
      "symbol": "BTC_USDT",
      "clientOrderId": "16559590087220001",
      "side": "BUY",
      "type": "LIMIT",
      "timeInForce": "GTC",
      "bizType": "SPOT",
      "price": 40000,
      "quantity": 2,
      "quoteQty": 80000
    }
  ]
}
```

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "batchId": "123",                       // 批次號 
    "items": [                              //訂單集合
      {
        "index": "0",                       // 下標，從0開始 
        "clientOrderId": "123",             // 客戶端訂單ID 
        "orderId": "123",                   // 訂單ID 
        "rejected": false,                  // 是否拒單 
        "reason": "invalid price precision" // 拒單原因 
      }
    ]
  }
}
```
