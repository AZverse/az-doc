---
title: "Cancel Order or Trigger Order"
sidebar_position: 27
sidebar_label: "Cancel Order or Trigger Order"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order-entrust/cancel`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| type | `string` | true | N/A | Type:ORDER(limit and market order);ENTRUST(trigger order) | ORDER;ENTRUST |
| id | `integer` | true | N/A | id |  |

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
