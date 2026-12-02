---
title: "Cancel Reverse Trigger Orders"
sidebar_position: 21
sidebar_label: "Cancel Reverse Trigger Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/cancel-reverse-plan`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| entrustId | `integer` | true | N/A | Reverse trigger order ID |  |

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
