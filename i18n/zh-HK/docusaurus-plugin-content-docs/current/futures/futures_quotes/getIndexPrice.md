---
title: "獲取單個交易對的指數價格"
sidebar_position: 11
sidebar_label: "獲取單個交易對的指數價格"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/symbol-index-price`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/getKLine?market=btc_usdt&type=1min&since=0");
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
  "returnCode": 0,
  "result": {
        "s": "btc_usdt",       //交易對
        "p": "109984.7526743", //價格
        "t": 1761980109615     //時間
  }
}
```
