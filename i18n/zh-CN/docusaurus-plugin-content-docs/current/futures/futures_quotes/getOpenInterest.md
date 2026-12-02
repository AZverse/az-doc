---
title: "获取交易对开仓量"
sidebar_position: 21
sidebar_label: "获取交易对开仓量"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/contract/open-interest`</span>

#### **限流规则**
1/s/ip <br> 注：此方法不需要签名

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |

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
  "result": {
        "symbol": "btc_usdt",               //交易对
        "openInterest": "222.6832",         //开仓量
        "openInterestUsd": "24442143.06946",//开仓价值
        "time": 1761985665202               //时间戳
  }
}
```
