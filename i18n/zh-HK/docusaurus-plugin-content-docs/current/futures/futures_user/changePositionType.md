---
title: "修改持倉模式"
sidebar_position: 17
sidebar_label: "修改持倉模式"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/user/v1/position/change-type`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| positionSide | `string` | false | N/A | 倉位方向 | LONG;SHORT |
| positionType | `string` | true | N/A | 倉位類型 | CROSSED;ISOLATED |
| positionTypeAllSymbol | `boolean` | false | N/A | 是否對所有交易對生效 |  |
| marginCoin | `string` | false | quoteCoin | 保證金幣種（可選，默認計價幣） |  |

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
