---
title: "Cancel Stop Limit"
sidebar_position: 8
sidebar_label: "Cancel Stop Limit"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/entrust/cancel-profit-stop`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| profitId | `integer` | true | N/A | Stop limit ID |  |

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
