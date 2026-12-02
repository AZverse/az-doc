---
title: "获取24h统计ticker"
sidebar_position: 11
sidebar_label: "获取24h统计ticker"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/ticker/24h`</span>

#### **限流规则**

1\.单个交易对：10/s/ip

2\.多个交易对：10/s/ip

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对  eg:btc_usdt |  |
| symbols | `array` | false |  | 交易对集合，优先级高于symbol。 eg: btc_usdt,eth_usdt |  |
| tags | `string` | false |  | 标签集合,逗号分割，当前仅支持 spot |  |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": [
    {
      "s": "btc_usdt",     //交易对(symbol)
      "ts": 1661856036925, //时间(time, ms)
      "cv": "0.0000",      //价格变动(change value)
      "r": "0.00",         //价格变动百分比(change rate)
      "o": "9000.0000",    //最早一笔(open)
      "l": "9000.0000",    //最低(low)
      "h": "9000.0000",    //最高(high)
      "c": "9000.0000",    //最后一笔(close)
      "v": "0.0136",       //成交量(quantity, base)
      "uv": "122.9940"     //成交额(volume, quote)
    }
  ]
}
```
