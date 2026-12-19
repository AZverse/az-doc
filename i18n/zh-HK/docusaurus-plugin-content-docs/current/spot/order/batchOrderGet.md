---
title: "批量獲取"
sidebar_position: 4
sidebar_label: "批量獲取"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/spot/batch-order`</span>

reponse 字段信息參考單筆訂單獲取接口

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderIds | `string` | true |  | 訂單ID集合，逗號分割，最多100個，例：6216559590087220004,6216559590087220004 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [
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
