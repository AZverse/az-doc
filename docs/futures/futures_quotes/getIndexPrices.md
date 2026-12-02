---
title: "Get Index Price for All Trading Pairs"
sidebar_position: 12
sidebar_label: "Get Index Price for All Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/index-price`</span>

Note：This method does not require a signature.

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
        "s": "eth_usdt",   //Trading pair
        "p": "3857.579503",//Price
        "t": 1761980457446 //Timestamp
    }
  ]
}
```
