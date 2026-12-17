---
title: "獲取交易對的深度信息（非 RPI）"
sidebar_position: 10
sidebar_label: "獲取交易對的深度信息（非 RPI）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/depth`</span>

> **非 RPI 深度。** 本接口只返回普通掛單，**不包含** RPI 訂單。如需包含 RPI 訂單的深度，請見 [獲取交易對的 RPI 深度信息](./getDepthRpi.md)。

#### **限流規則**
10/s/ip <br> 注：此方法不需要簽名

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| level | `integer` | true | N/A | 檔位（min:1,max:50） |  |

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
        "t": 1761979495332,  //時間
        "s": "btc_usdt",     //交易對
        "u": 1761965792147,  //updateId
        "b": [               //買單
            [
                "109923.4",
                "18679"
            ]
        ],
        "a": [               //賣單
            [
                "109923.5",
                "1773"
            ]
        ]
  }
}
```
