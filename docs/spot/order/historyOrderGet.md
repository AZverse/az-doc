---
title: "Query historical orders"
sidebar_position: 10
sidebar_label: "Query historical orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/history-order`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | Trading pair, if not filled in, represents all |  |
| bizType | `string` | false |  | SPOT, PREDICTION |  |
| side | `string` | false |  | BUY,SELL |  |
| type | `string` | false |  | LIMIT, MARKET |  |
| state | `string` | false |  | order <a href="../documentation/publicModule#orderStatus">state</a>, <br> PARTIALLY_FILLED,<br> FILLED,   CANCELED,<br> REJECTED,EXPIRED |  |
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
    "items": [   //For field information, refer to the Get single interface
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
}
```
