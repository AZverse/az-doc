---
title: "查询所有交易对杠杆分层"
sidebar_position: 6
sidebar_label: "查询所有交易对杠杆分层"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/leverage/bracket/list`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbols | `string` | false | N/A | 交易对，多个用逗号分隔（自动去除空格、忽略空项）；不传则返回全部 |  |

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
      "symbol": "eth_usdt",
      "leverageBrackets": [
        {
            "symbol": "eth_usdt",       //交易对
            "bracket": 1,               //档位
            "maxNominalValue": "50000", //该层最大名义价值
            "maintMarginRate": "0.004", //维持保证金率
            "startMarginRate": "0.005", //起始保证金率
            "maxStartMarginRate": "0.05", //最大起始保证金率
            "maxLeverage": "125",       //最大杠杆倍数
            "minLeverage": "1"          //最小杠杆倍数
        }
      ]
    }
  ]
}
```
