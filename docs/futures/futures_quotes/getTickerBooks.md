---
title: "Get Ask Bid Market Information for All Trading Pairs"
sidebar_position: 19
sidebar_label: "Get Ask Bid Market Information for All Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker/books`</span>

Note：This method does not require a signature.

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
        "s": "btc_usdt",    //Trading pair
        "ts": 1761983754635, //Timestamp
        "u": null,           //matching book updateId (null for batch endpoint)
        "ap": "110045.0",   //ask price
        "aq": "13619",      //ask amount
        "bp": "110044.9",   //bid price
        "bq": "9667"        //bid amount
    }
  ]
}
```
