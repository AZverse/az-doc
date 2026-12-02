---
title: "Get a list of currency assets"
sidebar_position: 3
sidebar_label: "Get a list of currency assets"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/balances`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| currencies | `string` | false |  | List of currencies, comma separated,eg:  usdt,btc |  |
| queryAccountId | `long` | false |  | Query account id. Defaults to the current account id if not passed. A master account is not allowed to be queried |  |
| filterIsDisplayFalse | `boolean` | false | true | Whether to filter out currencies whose isDisplay is false |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "totalUsdtAmount": "0",      //total assets converted to USDT
    "availableUsdtAmount": "0",  //available assets converted to USDT
    "totalBtcAmount": "0",       //total assets converted to BTC
    "assets": [
      {
        "currency": "string",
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
    ]
  }
}
```
