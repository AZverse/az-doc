---
title: "获取交易对的最新成交信息"
sidebar_position: 9
sidebar_label: "获取交易对的最新成交信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/deal`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| num | `integer` | false | 50 | 数量 |  |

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
        "t": 1761978847393, //成交时间
        "s": "btc_usdt",    //交易对
        "p": "110088.8",    //成交价
        "a": "3",           //成交量
        "m": "BID"          //买卖方向
    }
  ]
}
```
