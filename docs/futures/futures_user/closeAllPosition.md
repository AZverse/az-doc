---
title: "Close All"
sidebar_position: 12
sidebar_label: "Close All"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/user/v1/position/close-all`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair (closes all positions if not passed) |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": true,
  "returnCode": 0
}
```

