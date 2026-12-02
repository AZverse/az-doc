---
title: "Get a single currency asset"
sidebar_position: 2
sidebar_label: "Get a single currency asset"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/balance`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| currency | `string` | true |  | eg:usdt |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "currency": "usdt",
    "currencyId": 0,
    "frozenAmount": "0",       //unavailable (freeze + lock + order + withdraw)
    "freeze": "0",             //freeze
    "lock": "0",               //lock
    "trade": "0",              //order (entrust)
    "withdraw": "0",           //withdraw
    "availableAmount": "0",    //available amount
    "totalAmount": "0",        //total amount
    "convertBtcAmount": "0",   //converted BTC amount
    "convertUsdtAmount": "0",  //converted USDT amount
    "convertAvailableUsdtAmount": "0"  //converted USDT available amount
  }
}
```
