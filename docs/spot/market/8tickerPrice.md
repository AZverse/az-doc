---
title: "Get latest prices ticker"
sidebar_position: 9
sidebar_label: "Get latest prices ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/price`</span>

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
      "p": "9000.0000"      //price
    }
  ]
}
```
