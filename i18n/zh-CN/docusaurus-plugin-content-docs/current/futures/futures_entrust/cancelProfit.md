---
title: "撤销止盈止损"
sidebar_position: 8
sidebar_label: "撤销止盈止损"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/cancel-profit-stop`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| profitId | `integer` | true | N/A | 止盈止损id |  |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getKLine?market=btc_usdt&type=1min&since=0");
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
