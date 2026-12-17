---
title: "获取 RPI 深度数据"
sidebar_position: 4.5
sidebar_label: "获取 RPI 深度数据"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/depth/rpi`</span>

> **RPI 深度（包含 RPI 订单）。** RPI 订单是只挂单（post-only）的订单，只能与零售吃单成交。RPI 视图 = 普通（非 RPI）挂单 **加上** 不与对侧普通最优价交叉的 RPI 挂单：RPI 买单仅在价格低于普通卖一时显示，RPI 卖单仅在价格高于普通买一时显示（对侧没有普通挂单时，本侧 RPI 挂单全部显示）。
>
> 每档为 `[price, total, nonRpi]`：
> * `nonRpi`：该价位的普通（非 RPI）挂单量；数值为 0 表示该档只有 RPI 挂单。
> * `total`：`nonRpi` + 可见的 RPI 挂单量。该价位的 RPI 挂单量 = `total - nonRpi`。
>
> `total` 为 0 的档位不返回。
>
> 不含 RPI 订单的普通深度请见 [获取深度数据（非 RPI）](./3depth.md)。

#### **限流规则**
10/s/ip <br> 注：此方法不需要签名

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易对  eg:btc_usdt |  |
| limit | `number` | false | 50 | 有效最小100条：小于100的值（包括默认值50）按100处理 | 1~1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": {
    "symbol": "btc_usdt",
    "timestamp": 1662445330524,
    "lastUpdateId": 1662445330525,     //最后更新记录
    "bids": [                               //买单，每档 [价格, total, nonRpi]
      [
        "200.5000",                         //price
        "1.200000",                         //total
        "0.000000"                          //nonRpi  (该价位只有 RPI 挂单：nonRpi = 0)
      ],
      [
        "200.0000",
        "1.996000",
        "0.996000"                          //普通 + RPI：RPI 挂单量 = total - nonRpi
      ],
      [
        "100.0000",
        "0.001000",
        "0.001000"                          //只有普通挂单：total = nonRpi
      ]
    ],
    "asks": []                              //卖单，每档 [价格, total, nonRpi]
  }
}
```
