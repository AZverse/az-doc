---
title: "获取所有交易对的标记价格"
sidebar_position: 14
sidebar_label: "获取所有交易对的标记价格"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/mark-price`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对 |  |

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
        "s": "btc_usdt",   //交易对
        "p": "110099.3",   //价格
        "t": 1761981389615 //时间戳
    }
  ]
}
```
