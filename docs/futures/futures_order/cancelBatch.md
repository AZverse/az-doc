---
title: "Cancel All Orders"
sidebar_position: 7
sidebar_label: "Cancel All Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/cancel-all`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `String` | true | N/A | Trading pair (cancel all trading pair orders if pass "") |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": true,
  "returnCode": 0
}
```
