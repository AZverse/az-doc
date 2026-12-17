---
title: "获取交易对的深度信息（非 RPI）"
sidebar_position: 10
sidebar_label: "获取交易对的深度信息（非 RPI）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/depth`</span>

> **非 RPI 深度。** 本接口只返回普通挂单，**不包含** RPI 订单。如需包含 RPI 订单的深度，请见 [获取交易对的 RPI 深度信息](./getDepthRpi.md)。

#### **限流规则**
10/s/ip <br> 注：此方法不需要签名

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| level | `integer` | true | N/A | 档位（min:1,max:50） |  |

**Java**

```java
public void getDepth() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/q/depth?symbol=btc_usdt&level=20");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "t": 1761979495332,  //时间
        "s": "btc_usdt",     //交易对
        "u": 1761965792147,  //updateId
        "b": [               //买单
            [
                "109923.4",
                "18679"
            ]
        ],
        "a": [               //卖单
            [
                "109923.5",
                "1773"
            ]
        ]
  }
}
```
