---
title: "獲取最新價格ticker"
sidebar_position: 9
sidebar_label: "獲取最新價格ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/price`</span>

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
      "p": "9000.0000"     //價格(price)
    }
  ]
}
```
