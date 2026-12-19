---
title: "Get ADL Information"
sidebar_position: 13
sidebar_label: "Get ADL Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/position/adl`</span>

#### **Limit Flow Rules**

200/s/apikey

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
      "longQuantile": 0, //long position adl
      "shortQuantile": 0, //Short position adl
      "symbol": "" //Trading pair
    }
  ],
  "returnCode": 0
}
```
