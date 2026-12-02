---
title: "调整杠杆倍数"
sidebar_position: 9
sidebar_label: "调整杠杆倍数"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/user/v1/position/adjust-leverage`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| positionSide | `string` | false | N/A | 仓位方向 | LONG;SHORT |
| leverage | `integer` | true | N/A | 杠杆倍数 |  |
| specId | `number` | false | N/A | 体验金券id |  |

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
  "msgInfo": "success",
  "result": null,
  "returnCode": 0
}
```
