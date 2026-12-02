---
title: "Query the list of recent transactions"
sidebar_position: 6
sidebar_label: "Query the list of recent transactions"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/trade/recent`</span>

#### **Limit Flow Rules**
10/s/ip

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | trading pair |  |
| limit | `number` | false | 200 |  | 1，1000 |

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
      "i": 0,           //ID
      "t": 0,           //transaction time
      "s": "btc_usdt",  //symbol
      "p": "string",    //transaction price
      "a": "string",    //transaction quantity (base)
      "v": "string",    //transaction volume (quote)
      "m": "BID"        //taker side: BID or ASK
    }
  ]
}
```
