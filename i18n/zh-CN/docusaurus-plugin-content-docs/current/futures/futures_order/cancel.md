---
title: "撤销订单"
sidebar_position: 6
sidebar_label: "撤销订单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/cancel`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `Integer` | true | N/A | 订单id |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": "554853671570656384", //订单id
  "returnCode": 0
}
```
