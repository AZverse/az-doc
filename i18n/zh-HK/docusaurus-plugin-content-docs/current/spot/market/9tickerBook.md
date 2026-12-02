---
title: "獲取最優掛單ticker"
sidebar_position: 10
sidebar_label: "獲取最優掛單ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/book`</span>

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
      "s": "btc_usdt",      //交易對(symbol)
      "ts": 1661856036925,  //最後更新時間(last updated time, ms)
      "u": 137333589606963580,  //撮合book版本號(updateId)
      "ap": null,           //asks price(賣一價)
      "aq": null,           //asks qty(賣一量)
      "bp": null,           //bids price(買一價)
      "bq": null            //bids qty(買一量)
    }
  ]
}
```
