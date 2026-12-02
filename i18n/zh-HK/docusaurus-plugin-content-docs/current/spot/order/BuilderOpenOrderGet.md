---
title: "builder掛單查詢"
sidebar_position: 12
sidebar_label: "builder掛單查詢"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/builder-order/open-list`</span>

#### **限流規則**
10/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| address | `string` | false |  | 用戶錢包地址 |  |
| fromId | `number` | false |  | 起始ID |  |
| direction | `string` | false |  | 查詢方向:PREV, NEXT |  |
| limit | `number` | false | 20 | 限制數量,最大100 |  |
| startTime | `number` | false |  | 開始時間 eg:1657682804112 |  |
| endTime | `number` | false |  | 結束時間 |  |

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
    "items": [   //For field information, refer to the Get single interface
      {
          "address": "0x0804ff769413ffc61e1125af5fbef7bedf26b6eb", //user wallet address
          "symbol": "mathbb_usdt",
          "orderId": "587924670845472321",
          "clientOrderId": "o_2017624598169780225",
          "baseCurrency": "mathbb",
          "quoteCurrency": "usdt",
          "side": "BUY",
          "type": "LIMIT",
          "timeInForce": "GTC",
          "price": "2.0495",
          "origQty": "0.1095",
          "origQuoteQty": "0.22442025",
          "executedQty": "0.0000",
          "tradeBase": "0.0000",
          "tradeQuote": "0.0000",
          "fee": "0",
          "builderFee": "0",
          "symbolType": "normal",
          "closed": false,
          "state": "NEW",
          "time": 1769874164641
      }
    ]
  }
}
```
