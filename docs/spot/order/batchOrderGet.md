---
title: "Get batch"
sidebar_position: 4
sidebar_label: "Get batch"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/spot/batch-order`</span>

reponse field information, refer to the Get single interface

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderIds | `string` | true |  | order Ids, up to 100, eg:  6216559590087220004, <br>6216559590087220004 |  |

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
