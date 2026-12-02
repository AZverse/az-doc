---
title: "Cancel Orders"
sidebar_position: 6
sidebar_label: "Cancel Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/cancel`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `Integer` | true | N/A | Order ID |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": "554853671570656384", //Order ID
  "returnCode": 0
}
```
