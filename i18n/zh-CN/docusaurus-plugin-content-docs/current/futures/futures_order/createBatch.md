---
title: "批量下单"
sidebar_position: 3
sidebar_label: "批量下单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v2/order/create-batch`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| list | `string` | true | N/A | 下单数据的list集合 |  |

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
