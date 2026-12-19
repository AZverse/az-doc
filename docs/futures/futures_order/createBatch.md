---
title: "Bulk Orders"
sidebar_position: 3
sidebar_label: "Bulk Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v2/order/create-batch`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| (request body) | `array` | true | N/A | JSON array of order objects in the request body; each element uses the same fields as [Create Orders](./create.md) |  |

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
      "clientOrderId": "abc123",   //Client order ID
      "orderId": "100001",         //Order ID
      "createState": 1             //Create state (1: success)
    }
  ],
  "returnCode": 0
}
```
