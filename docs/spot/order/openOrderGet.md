---
title: "Query the current pending order"
sidebar_position: 8
sidebar_label: "Query the current pending order"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/open-order`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | Trading pair, if not filled in, represents all |  |
| bizType | `string` | false |  | SPOT, PREDICTION |  |
| side | `string` | false |  | BUY,SELL |  |
| limit | `number` | false | 1000 | Limit number | 1，1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [      //For field information, refer to the Get single interface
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
