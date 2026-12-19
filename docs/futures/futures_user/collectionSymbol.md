---
title: "Collect Trading Pair"
sidebar_position: 14
sidebar_label: "Collect Trading Pair"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/user/v1/user/collection/add`</span>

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
