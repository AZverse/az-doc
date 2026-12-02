---
title: "查詢歷史成交列表"
sidebar_position: 7
sidebar_label: "查詢歷史成交列表"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/trade/history`</span>

#### **限流規則**
10/s/ip

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易對 |  |
| limit | `number` | false | 200 | 數量 | 1，1000 |
| direction | `string` | true |  | 查詢方向 | PREV-上一頁,NEXT-下一頁 |
| fromId | `number` | false |  | 起始ID，eg: 6216559590087220004 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": false,     //是否有上一頁
    "hasNext": true,      //是否有下一頁
    "items": [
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
}
```
