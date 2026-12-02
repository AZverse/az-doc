---
title: "Get the best pending order ticker"
sidebar_position: 10
sidebar_label: "Get the best pending order ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/book`</span>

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
      "ts": 1661856036925,  //last updated time (ms)
      "u": 137333589606963580,  //matching book updateId
      "ap": null,           //asks price(sell one price)
      "aq": null,           //asks qty(sell one quantity)
      "bp": null,           //bids price(buy one price)
      "bq": null            //bids qty(buy one quantity)
    }
  ]
}
```
