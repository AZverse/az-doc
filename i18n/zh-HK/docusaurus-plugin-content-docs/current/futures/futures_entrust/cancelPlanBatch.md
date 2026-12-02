---
title: "撤銷所有計劃委託"
sidebar_position: 3
sidebar_label: "撤銷所有計劃委託"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/cancel-all-plan`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易對，例如btc_usdt（不傳時撤銷所有交易對） |  |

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
