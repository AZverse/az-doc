---
title: "修改持仓模式"
sidebar_position: 17
sidebar_label: "修改持仓模式"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/user/v1/position/change-type`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| positionSide | `string` | false | N/A | 仓位方向 | LONG;SHORT |
| positionType | `string` | true | N/A | 仓位类型 | CROSSED;ISOLATED |
| positionTypeAllSymbol | `boolean` | false | N/A | 是否对所有交易对生效 |  |
| marginCoin | `string` | false | quoteCoin | 保证金币种（可选，默认计价币） |  |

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
  "result": {},
  "returnCode": 0
}
```
