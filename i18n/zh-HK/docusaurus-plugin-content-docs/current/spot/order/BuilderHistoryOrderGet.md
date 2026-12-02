---
title: "builder歷史訂單查詢"
sidebar_position: 11
sidebar_label: "builder歷史訂單查詢"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/builder-order/list-history`</span>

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
    "items": [   //內容信息參考單筆獲取訂單接口
      {
        "address": "0x0804ff769413ffc61e1125af5fbef7bedf26b6eb",  //用戶錢包地址
        "symbol": "mathbb_usdt",
        "orderId": "587922216896613953",
        "clientOrderId": "o_2017622144220921857",
        "baseCurrency": "mathbb",
        "quoteCurrency": "usdt",
        "side": "BUY",
        "type": "LIMIT",
        "timeInForce": "GTC",
        "price": "2.0500",
        "origQty": "0.1482",
        "origQuoteQty": "0.30381",
        "executedQty": "0.1482",
        "tradeBase": "0.1482",      //成交標的(成交數量)
        "tradeQuote": "0.30120168", //成交報價(成交金額)
        "avgPrice": "2.0324",
        "fee": "0.0001",
        "builderFee": "0",
        "symbolType": "normal",
        "closed": true,
        "state": "FILLED",
        "time": 1769873579574,
        "updatedTime": 1769873579620
      }
    ]
  }
}
```
