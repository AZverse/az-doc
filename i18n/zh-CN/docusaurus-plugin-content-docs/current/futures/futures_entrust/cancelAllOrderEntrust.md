---
title: "撤销所有委托（限价/市价/计划）"
sidebar_position: 28
sidebar_label: "撤销所有委托（限价/市价/计划）"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order-entrust/cancel-all`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对，例如btc_usdt（不传时撤销所有交易对委托） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": true,
  "returnCode": 0
}
```
