---
title: "获取交易对的 RPI 深度信息"
sidebar_position: 10.5
sidebar_label: "获取交易对的 RPI 深度信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/depth/rpi`</span>

> **RPI 深度（包含 RPI 订单）。** RPI 订单是只挂单（post-only）的订单，只能与零售吃单成交。RPI 视图 = 普通（非 RPI）挂单 **加上** 不与对侧普通最优价交叉的 RPI 挂单：RPI 买单仅在价格低于普通卖一时显示，RPI 卖单仅在价格高于普通买一时显示（对侧没有普通挂单时，本侧 RPI 挂单全部显示）。
>
> 每档为 `[price, total, nonRpi]`：
> * `nonRpi`：该价位的普通（非 RPI）挂单量；数值为 0 表示该档只有 RPI 挂单。
> * `total`：`nonRpi` + 可见的 RPI 挂单量。该价位的 RPI 挂单量 = `total - nonRpi`。
>
> `total` 为 0 的档位不返回。
>
> 不含 RPI 订单的普通深度请见 [获取交易对的深度信息（非 RPI）](./getDepth.md)。

#### **限流规则**
10/s/ip <br> 注：此方法不需要签名

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| level | `integer` | true | N/A | 档位（min:1,max:1000） |  |

**Java**

```java
public void getRpiDepth() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/q/depth/rpi?symbol=btc_usdt&level=20");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": null,
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "t": 1761979495332,  //时间戳
        "s": "btc_usdt",     //交易对
        "u": 1761965792147,  //updateId
        "b": [               //买盘，每档 [价格, total, nonRpi]
            [
                "109923.4",  //price
                "5.2",       //total
                "0"          //nonRpi  (该价位只有 RPI 挂单：nonRpi = 0)
            ],
            [
                "109923.0",
                "18679",
                "18600"      //普通 + RPI：RPI 挂单量 = total - nonRpi
            ]
        ],
        "a": [               //卖盘，每档 [价格, total, nonRpi]
            [
                "109923.5",
                "1773",
                "1773"       //只有普通挂单：total = nonRpi
            ]
        ]
  }
}
```
