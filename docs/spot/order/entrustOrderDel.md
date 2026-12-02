---
title: "Cancel entrust order"
sidebar_position: 15
sidebar_label: "Cancel entrust order"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/az/spot/entrust-order/{entrustOrderId}`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| entrustOrderId | `number` | true |  | entrust order id |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "orderId": "6216559590087220004",       // entrust order id
    "cancelId": "6216559590087220005",      // cancel id
    "clientCancelId": "16559590087220001"   // client cancel id
  }
}
```
