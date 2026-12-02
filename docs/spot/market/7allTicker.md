---
title: "Full ticker"
sidebar_position: 8
sidebar_label: "Full ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker`</span>

#### **Limit Flow Rules**

1\.single symbol：10/s/ip

2\.multiple symbols：10/s/ip

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | trading pair  eg:btc_usdt |  |
| symbols | `array` | false |  | Collection of trading pairs. Priority is higher than symbol. eg: btc_usdt,eth_usdt |  |
| tags | `string` | false |  | Set of tags, separated by commas, currently only supports spot |  |
| type | `string` | false | normal | symbol type, eg: normal |  |

**Response**

```json
{
    "rc": 0,
    "mc": "SUCCESS",
    "ma": [],
    "result": [
          {
            "s": "btc_usdt",        //symbol
            "ts": 1662444879425,    //update time (ms)
            "cv": "0.00",           //change value
            "r": "0.0000",          //change rate
            "o": "200.00",          //open
            "l": "200.00",          //low
            "h": "200.00",          //high
            "c": "200.00",          //close
            "v": "0.002",           //quantity (base)
            "uv": "0.40",           //volume (quote)
            "ap": null,             //asks price(sell one price)
            "aq": null,             //asks qty(sell one quantity)
            "bp": null,             //bids price(buy one price)
            "bq": null              //bids qty(buy one quantity)
            }
        ]
}
```
