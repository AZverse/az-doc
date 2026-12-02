---
title: "单笔撤单"
sidebar_position: 3
sidebar_label: "单笔撤单"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/az/spot/order/{orderId}`</span>

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `number` | true |  | 订单ID |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "orderId": "6216559590087220004",       //订单ID
    "cancelId": "6216559590087220005",      //撤单ID
    "clientCancelId": "16559590087220001"   //客户端撤单ID
  }
}
```
