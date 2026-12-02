---
title: "批量下單"
sidebar_position: 3
sidebar_label: "批量下單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v2/order/create-batch`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| list | `string` | true | N/A | 下單數據的list集合 |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getMarketConfig");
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
  "result": true,
  "returnCode": 0
}
```
