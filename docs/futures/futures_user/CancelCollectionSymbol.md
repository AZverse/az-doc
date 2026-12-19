---
title: "Cancel Trading Pair Collection"
sidebar_position: 15
sidebar_label: "Cancel Trading Pair Collection"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/user/v1/user/collection/cancel`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |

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
