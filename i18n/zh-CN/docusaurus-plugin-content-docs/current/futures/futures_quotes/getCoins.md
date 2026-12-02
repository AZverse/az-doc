---
title: "获取交易对币种"
sidebar_position: 2
sidebar_label: "获取交易对币种"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/symbol/coins`</span>

注：**此方法不需要签名**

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
  "returnCode": 0
  "result": [
      "usdt"
   ],
}
```
