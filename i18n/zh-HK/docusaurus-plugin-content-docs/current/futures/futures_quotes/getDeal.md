---
title: "獲取交易對的最新成交信息"
sidebar_position: 9
sidebar_label: "獲取交易對的最新成交信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/deal`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| num | `integer` | false | 50 | 數量 |  |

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
  "result": [
    {
        "t": 1761978847393, //成交時間
        "s": "btc_usdt",    //交易對
        "p": "110088.8",    //成交價
        "a": "3",           //成交量
        "m": "BID"          //買賣方向
    }
  ]
}
```
