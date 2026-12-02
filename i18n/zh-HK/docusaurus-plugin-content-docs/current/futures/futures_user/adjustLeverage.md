---
title: "調整槓桿倍數"
sidebar_position: 9
sidebar_label: "調整槓桿倍數"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/user/v1/position/adjust-leverage`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| positionSide | `string` | false | N/A | 倉位方向 | LONG;SHORT |
| leverage | `integer` | true | N/A | 槓桿倍數 |  |
| specId | `number` | false | N/A | 體驗金券id |  |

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
