---
title: "Get Index Price for Single Trading Pair"
sidebar_position: 11
sidebar_label: "Get Index Price for Single Trading Pair"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/symbol-index-price`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/getKLine?market=btc_usdt&type=1min&since=0");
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
        "s": "btc_usdt",       //Trading pair
        "p": "109984.7526743", //Price
        "t": 1761980109615     //Timestamp
  }
}
```
