---
title: "获取所有交易对的指数价格"
sidebar_position: 12
sidebar_label: "获取所有交易对的指数价格"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/index-price`</span>

注：**此方法不需要签名**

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
        "s": "eth_usdt",   //交易对
        "p": "3857.579503",//价格
        "t": 1761980457446 //时间
    }
  ]
}
```
