---
title: "查詢近期成交列表"
sidebar_position: 6
sidebar_label: "查詢近期成交列表"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/trade/recent`</span>

#### **限流規則**
10/s/ip

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易對 |  |
| limit | `number` | false | 200 | 數量 | 1，1000 |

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
      "t": 0,           //成交時間(time)
      "s": "btc_usdt",  //交易對(symbol)
      "p": "string",    //成交價(price)
      "a": "string",    //成交量(quantity, base)
      "v": "string",    //成交額(volume, quote)
      "m": "BID"        //taker方向: BID或ASK
    }
  ]
}
```
