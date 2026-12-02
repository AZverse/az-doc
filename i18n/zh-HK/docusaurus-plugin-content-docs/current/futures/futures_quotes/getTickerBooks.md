---
title: "獲取全交易對的買一賣一行情信息"
sidebar_position: 19
sidebar_label: "獲取全交易對的買一賣一行情信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker/books`</span>

注：**此方法不需要簽名**

**Java**

```java
public void getTickerBokk() {
	String text = HttpUtil.get(URL + "/data/api//az/future/market/v1/public/q/ticker/books?symbol=btc_usdt");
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
          "s": "btc_usdt",    //交易對
          "ts": 1761983754635, //時間戳
          "u": null,           //撮合 book 版本號(updateId,批量接口爲 null)
          "ap": "110045.0",   //賣一價格
          "aq": "13619",      //賣一數量
          "bp": "110044.9",   //買一價格
          "bq": "9667"        //買一數量
    }
  ]
}
```
