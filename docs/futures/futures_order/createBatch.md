---
title: "Bulk Orders"
sidebar_position: 3
sidebar_label: "Bulk Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v2/order/create-batch`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| list | `string` | true | N/A | List collection of order data |  |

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
