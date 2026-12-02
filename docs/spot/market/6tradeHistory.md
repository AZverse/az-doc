---
title: "Query historical transaction list"
sidebar_position: 7
sidebar_label: "Query historical transaction list"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/trade/history`</span>

#### **Limit Flow Rules**
10/s/ip

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | trading pair |  |
| limit | `number` | false | 200 |  | 1，1000 |
| direction | `string` | true |  | query direction | PREV-previous page,NEXT-next page |
| fromId | `number` | false |  | Start ID，eg: 6216559590087220004 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": false,     //has previous page
    "hasNext": true,      //has next page
    "items": [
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
}
```
