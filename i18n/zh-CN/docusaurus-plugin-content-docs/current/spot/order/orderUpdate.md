---
title: "单笔改单（限价）"
sidebar_position: 5
sidebar_label: "单笔改单（限价）"
---

<span class="api-method api-put">PUT</span>

<span class="api-path">`/az/spot/order/{orderId}`</span>

#### **限流规则**
50/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `number` | true |  | 订单号 |  |
| price | `number` | true |  | 价格 |  |
| quantity | `number` | true |  | 数量 |  |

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
    "modifyId": "407329711723834560",       //修改ID
    "clientModifyId": "16559590087220001"   //客户端修改ID
  }
}
```
