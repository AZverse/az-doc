---
title: "获取交易对的k线信息"
sidebar_position: 15
sidebar_label: "获取交易对的k线信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/kline`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| interval | `string` | true | N/A | 时间间隔 | 1m;3m;5m;15m;30m;1h;2h;4h;6h;8h;12h;1d;2d;3d;1w;1M |
| startTime | `integer` | false | 当前时间 | 起始时间 |  |
| endTime | `integer` | false | 当前时间 | 结束时间 |  |
| limit | `integer` | false | 500 | 限制条数 |  |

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
        "s": "btc_usdt",    //交易对
        "p": "btc_usdt",    //交易对pair
        "t": 1761981840000, //时间戳
        "o": "110099.8",    //开始价
        "c": "110134.7",    //结束价
        "h": "110134.8",    //最高价
        "l": "110089.3",    //最低价
        "a": "2998",        //成交量
        "v": "33010.77054"  //成交额
    }
  ]
}
```
