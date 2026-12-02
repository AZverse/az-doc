---
title: "獲取24h統計ticker"
sidebar_position: 11
sidebar_label: "獲取24h統計ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/24h`</span>

#### **限流規則**

1\.單個交易對：10/s/ip

2\.多個交易對：10/s/ip

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易對  eg:btc_usdt |  |
| symbols | `array` | false |  | 交易對集合，優先級高於symbol。 eg: btc_usdt,eth_usdt |  |
| tags | `string` | false |  | 標籤集合,逗號分割，當前僅支持 spot |  |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": [
    {
      "s": "btc_usdt",     //交易對(symbol)
      "ts": 1661856036925, //時間(time, ms)
      "cv": "0.0000",      //價格變動(change value)
      "r": "0.00",         //價格變動百分比(change rate)
      "o": "9000.0000",    //最早一筆(open)
      "l": "9000.0000",    //最低(low)
      "h": "9000.0000",    //最高(high)
      "c": "9000.0000",    //最後一筆(close)
      "v": "0.0136",       //成交量(quantity, base)
      "uv": "122.9940"     //成交額(volume, quote)
    }
  ]
}
```
