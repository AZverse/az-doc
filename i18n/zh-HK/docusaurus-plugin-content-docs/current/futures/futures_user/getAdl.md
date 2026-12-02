---
title: "獲取ADL信息"
sidebar_position: 13
sidebar_label: "獲取ADL信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position/adl`</span>

#### **限流規則**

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
  "result": [
    {
      "longQuantile": 0, //多頭adl
      "shortQuantile": 0, //空頭adl
      "symbol": "" //交易對
    }
  ],
  "returnCode": 0
}
```
