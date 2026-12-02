---
title: "获取资金费率"
sidebar_position: 18
sidebar_label: "获取资金费率"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/funding-rate`</span>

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
        "fundingRate": -1.53695081E-4,      //最新资金费率
        "nextCollectionTime": 1761984000000,//下次收取时间
        "collectionInternal": 1             //收取时间间隔（时）
  }
}
```
