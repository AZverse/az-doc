---
title: "获取交易对深度信息"
sidebar_position: 2
sidebar_label: "获取交易对深度信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/cg/orderbook`</span>

Note：这个方法不需要签名

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对，例如BTC-USDT |  |
| level | `int` | false | 50 |  | 0-200 |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/cg/orderbook");
	System.out.println(text);
}
```

**Response**

```json
{
      "ticker_id": "BTC-USDT",
      "timestamp": 1761987036772,
      "bids": [
        [
          "110166.2",
          "16515"
        ]
      ],
      "asks": [
        [
          "110166.3",
          "7092"
        ]
      ]
}
```
