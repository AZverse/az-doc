---
title: "获取ADL信息"
sidebar_position: 13
sidebar_label: "获取ADL信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position/adl`</span>

#### **限流规则**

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
      "longQuantile": 0, //多头adl
      "shortQuantile": 0, //空头adl
      "symbol": "" //交易对
    }
  ],
  "returnCode": 0
}
```
