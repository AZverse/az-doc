---
title: "List of Collected Trading Pairs"
sidebar_position: 16
sidebar_label: "List of Collected Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/user/collection/list`</span>

#### **Limit Flow Rules**

200/s/apikey

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/user/v1/getMarketConfig");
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
  "msgInfo": "",
  "result": [],
  "returnCode": 0
}
```
