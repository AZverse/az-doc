---
title: "Get Trading Pair Currency"
sidebar_position: 2
sidebar_label: "Get Trading Pair Currency"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/symbol/coins`</span>

Note：This method does not require a signature.

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/getMarketConfig");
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
  "result": [
      "usdt"
  ]
}
```
