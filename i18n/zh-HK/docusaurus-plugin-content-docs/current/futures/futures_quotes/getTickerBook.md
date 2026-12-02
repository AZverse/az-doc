---
title: "獲取指定交易對的買一賣一行情信息"
sidebar_position: 18
sidebar_label: "獲取指定交易對的買一賣一行情信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker/book`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |

**Java**

```java
public void getTickerBokk() {
	String text = HttpUtil.get(URL + "/data/api//az/future/market/v1/public/q/ticker/book?symbol=btc_usdt");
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
          "s": "btc_usdt",    //交易對
          "ts": 1761983754635,     //時間戳
          "u": 137333589606963580, //撮合 book 版本號(updateId)
          "ap": "110045.0",   //賣一價格
          "aq": "13619",      //賣一數量
          "bp": "110044.9",   //買一價格
          "bq": "9667"        //買一數量
  }
}
```
