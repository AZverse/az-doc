---
title: "撤销所有止盈止损"
sidebar_position: 9
sidebar_label: "撤销所有止盈止损"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/cancel-all-profit-stop`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对，例如btc_usdt（不传时撤销所有交易对） |  |
| positionType | `string` | false | N/A | 仓位类型（不传时撤销所有仓位类型） | CROSSED;ISOLATED |
| positionSide | `string` | false | N/A | 仓位方向（不传时撤销所有方向） | LONG;SHORT |
| closeType | `string` | false | N/A | 止盈止损平仓类型（不传时撤销所有类型） | FIXED;ALL |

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
