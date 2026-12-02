---
title: "Get 24h statistics ticker"
sidebar_position: 11
sidebar_label: "Get 24h statistics ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/24h`</span>

#### **Limit Flow Rules**

1\.single symbol：10/s/ip

2\.multiple symbols：10/s/ip

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | trading pair  eg:btc_usdt |  |
| symbols | `array` | false |  | Collection of trading pairs. Priority is higher than symbol. eg: btc_usdt,eth_usdt |  |
| tags | `string` | false |  | Set of tags, separated by commas, currently only supports spot |  |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": [
    {
      "s": "btc_usdt",      //symbol
      "ts": 1661856036925,  //time (ms)
      "cv": "0.0000",       //price change value
      "r": "0.00",          //price change rate
      "o": "9000.0000",     //open price
      "l": "9000.0000",     //lowest price
      "h": "9000.0000",     //highest price
      "c": "9000.0000",     //close price
      "v": "0.0136",        //transaction quantity (base)
      "uv": "122.9940"      //transaction amount (quote)
    }
  ]
}
```
