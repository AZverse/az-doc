---
title: "Get Depth Data of Trading Pairs (Non-RPI)"
sidebar_position: 10
sidebar_label: "Get Depth Data of Trading Pairs (Non-RPI)"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/depth`</span>

> **Non-RPI depth.** This endpoint returns the regular order book only; RPI orders are **not** included. For depth including RPI orders, see [Get RPI Depth Data of Trading Pairs](./getDepthRpi.md).

#### **Limit Flow Rules**
10/s/ip <br> Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |
| level | `integer` | true | N/A | Level(min:1,max:50) |  |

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
        "t": 1761979495332,  //Timestamp
        "s": "btc_usdt",     //Trading pair
        "u": 1761965792147,  //updateId
        "b": [               //BID
            [
                "109923.4",
                "18679"
            ]
        ],
        "a": [               //ASK
            [
                "109923.5",
                "1773"
            ]
        ]        
  }
}
```
