---
title: "撤销委托（限价/市价/计划）"
sidebar_position: 27
sidebar_label: "撤销委托（限价/市价/计划）"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order-entrust/cancel`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| type | `string` | true | N/A | 类型：ORDER(限价和市价委托);ENTRUST(计划委托) | ORDER;ENTRUST |
| id | `integer` | true | N/A | id |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {},
  "returnCode": 0
}
```
