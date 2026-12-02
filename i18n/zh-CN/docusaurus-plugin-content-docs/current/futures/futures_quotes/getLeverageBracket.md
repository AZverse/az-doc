---
title: "查询单个交易对杠杆分层"
sidebar_position: 5
sidebar_label: "查询单个交易对杠杆分层"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/leverage/bracket/detail`</span>

注：**此方法不需要签名**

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
    "symbol": "btc_usdt",
    "leverageBrackets": [
          {
            "symbol": "btc_usdt",       //交易对
            "bracket": 1,               //档位
            "maxNominalValue": "50000", //该层最大名义价值
            "maintMarginRate": "0.004", //维持保证金率
            "startMarginRate": "0.008", //起始保证金率
            "maxStartMarginRate": "0.05", //最大起始保证金率
            "maxLeverage": "125",       //最大杠杆倍数
            "minLeverage": "1"          //最小杠杆倍数
          }
    ]
  }
}
```
