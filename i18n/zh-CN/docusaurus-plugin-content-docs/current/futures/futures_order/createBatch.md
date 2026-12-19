---
title: "批量下单"
sidebar_position: 3
sidebar_label: "批量下单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v2/order/create-batch`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| (request body) | `array` | true | N/A | 请求体为 JSON 数组，每个元素为一笔订单，字段与[下单](./create.md)接口一致 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": [
    {
      "clientOrderId": "abc123",   //自定义订单id
      "orderId": "100001",         //订单id
      "createState": 1             //创建状态（1：成功）
    }
  ],
  "returnCode": 0
}
```
