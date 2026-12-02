---
title: "查詢當前掛單"
sidebar_position: 8
sidebar_label: "查詢當前掛單"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/open-order`</span>

#### **限流規則**
10/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易對，不傳代表所有 |  |
| bizType | `string` | false |  | 業務類型  SPOT-現貨, PREDICTION-預測市場 |  |
| side | `string` | false |  | BUY-買,SELL-賣 |  |
| limit | `number` | false | 1000 | 限制數量 | 1，1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [      //字段信息參考單筆訂單獲取接口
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
