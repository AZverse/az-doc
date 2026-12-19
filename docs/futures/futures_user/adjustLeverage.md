---
title: "Adjust Leverage"
sidebar_position: 9
sidebar_label: "Adjust Leverage"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/user/v1/position/adjust-leverage`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |
| positionSide | `string` | false | N/A | Position side | LONG;SHORT |
| leverage | `integer` | true | N/A | Leverage |  |
| specId | `number` | false | N/A | Trial fund (experience coupon) id |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": null,
  "returnCode": 0
}
```
