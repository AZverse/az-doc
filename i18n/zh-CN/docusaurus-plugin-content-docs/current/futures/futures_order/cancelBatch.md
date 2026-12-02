---
title: "撤销所有订单"
sidebar_position: 7
sidebar_label: "撤销所有订单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/cancel-all`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `String` | true | N/A | 交易对（传空字符串撤销所有交易对订单） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": true,
  "returnCode": 0
}
```
