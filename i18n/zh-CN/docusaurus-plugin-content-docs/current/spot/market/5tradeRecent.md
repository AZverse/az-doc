---
title: "查询近期成交列表"
sidebar_position: 6
sidebar_label: "查询近期成交列表"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/trade/recent`</span>

#### **限流规则**
10/s/ip

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易对 |  |
| limit | `number` | false | 200 | 数量 | 1，1000 |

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
      "t": 0,           //成交时间(time)
      "s": "btc_usdt",  //交易对(symbol)
      "p": "string",    //成交价(price)
      "a": "string",    //成交量(quantity, base)
      "v": "string",    //成交额(volume, quote)
      "m": "BID"        //taker方向: BID或ASK
    }
  ]
}
```
