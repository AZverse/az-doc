---
title: "Alter Reverse Trigger Orders"
sidebar_position: 22
sidebar_label: "Alter Reverse Trigger Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/update-reverse-plan`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| entrustId | `integer` | true | N/A | Reverse trigger order ID |  |
| triggerPriceType | `string` | true | N/A | Trigger price type:INDEX_PRICE(Index price)；MARK_PRICE(Mark price)；LATEST_PRICE(latest price) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| stopPrice | `number` | true | N/A | Trigger price |  |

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
