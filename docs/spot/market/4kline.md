---
title: "Get K-line data"
sidebar_position: 5
sidebar_label: "Get K-line data"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/kline`</span>

#### **Limit Flow Rules**
10/s/ip

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | trading pair  eg:btc_usdt |  |
| interval | `string` | true |  | K line type, eg:1m | [1m;3m;5m;15m;30m;1h;2h;4h;6h;8h;12h;1d;3d;1w;1M] |
| startTime | `number` | false |  | start timestamp |  |
| endTime | `number` | false |  | end timestamp |  |
| limit | `number` | false | 100 |  | 1~1000 |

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
      "t": 1662601014832,   //open time
      "o": "30000",         //open price
      "c": "32000",         //close price
      "h": "35000",         //highest price
      "l": "25000",         //lowest price
      "q": "512",           //transaction quantity
      "v": "15360000"       //transaction volume
    }
  ]
}
```
