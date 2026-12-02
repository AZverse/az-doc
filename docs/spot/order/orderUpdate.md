---
title: "Update Order(Limit)"
sidebar_position: 5
sidebar_label: "Update Order(Limit)"
---

<span class="api-method api-put">PUT</span>

<span class="api-path">`/az/spot/order/{orderId}`</span>

#### **Limit Flow Rules**
50/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `number` | true |  | order ID |  |
| price | `number` | true |  | Price |  |
| quantity | `number` | true |  | Quantity |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "orderId": "6216559590087220004",       //order id
    "modifyId": "407329711723834560",       //modify id
    "clientModifyId": "16559590087220001"   //client modify id
  }
}
```
