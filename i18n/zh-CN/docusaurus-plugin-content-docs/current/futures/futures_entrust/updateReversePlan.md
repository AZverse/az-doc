---
title: "修改计划反手"
sidebar_position: 22
sidebar_label: "修改计划反手"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/update-reverse-plan`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| entrustId | `integer` | true | N/A | 计划反手id |  |
| triggerPriceType | `string` | true | N/A | 触发价格类型：INDEX_PRICE(指数价格)；MARK_PRICE(标记价格)；LATEST_PRICE(最新价格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| stopPrice | `number` | true | N/A | 触发价格 |  |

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
