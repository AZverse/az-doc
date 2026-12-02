---
title: "Cancell order"
sidebar_position: 3
sidebar_label: "Cancell order"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/az/spot/order/{orderId}`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `number` | true |  |  |  |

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
    "cancelId": "6216559590087220005",      //cancel id
    "clientCancelId": "16559590087220001"   //client cancel id
  }
}
```
