---
title: "撤销计划委托"
sidebar_position: 2
sidebar_label: "撤销计划委托"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/entrust/cancel-plan`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| entrustId | `integer` | true | N/A | 计划委托id |  |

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
