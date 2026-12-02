---
title: "Query builder historical orders"
sidebar_position: 11
sidebar_label: "Query builder historical orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/builder-order/list-history`</span>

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
          "address": "0x0804ff769413ffc61e1125af5fbef7bedf26b6eb",  //User Wallet Address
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
          "tradeBase": "0.1482",      //Base Currency Executed Quantity
          "tradeQuote": "0.30120168", //Quote Currency Executed Quantity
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
