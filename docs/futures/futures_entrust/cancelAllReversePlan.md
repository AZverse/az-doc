---
title: "Cancel All Reverse Trigger Orders"
sidebar_position: 23
sidebar_label: "Cancel All Reverse Trigger Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/cancel-all-reverse-plan`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair, e.g. btc_usdt (cancels all trading pairs if not passed) |  |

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
