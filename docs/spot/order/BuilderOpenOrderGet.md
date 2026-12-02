---
title: "Query builder open orders"
sidebar_position: 12
sidebar_label: "Query builder open orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/builder-order/open-list`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| address | `string` | false |  | user wallet address |  |
| fromId | `number` | false |  | start id |  |
| direction | `string` | false |  | query direction:PREV, NEXT |  |
| limit | `number` | false | 20 | Limit number, max 100 |  |
| startTime | `number` | false |  | eg:1657682804112 |  |
| endTime | `number` | false |  |  |  |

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
