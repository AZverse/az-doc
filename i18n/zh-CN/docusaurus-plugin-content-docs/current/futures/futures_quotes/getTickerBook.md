---
title: "获取指定交易对的买一卖一行情信息"
sidebar_position: 18
sidebar_label: "获取指定交易对的买一卖一行情信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker/book`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |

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
          "s": "btc_usdt",    //交易对
          "ts": 1761983754635,     //时间戳
          "u": 137333589606963580, //撮合 book 版本号(updateId)
          "ap": "110045.0",   //卖一价格
          "aq": "13619",      //卖一数量
          "bp": "110044.9",   //买一价格
          "bq": "9667"        //买一数量
  }
}
```
