---
title: "Close All"
sidebar_position: 12
sidebar_label: "Close All"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/user/v1/position/close-all`</span>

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
  "result": true,
  "returnCode": 0
}
```
