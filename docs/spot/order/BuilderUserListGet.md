---
title: "Query builder user list"
sidebar_position: 13
sidebar_label: "Query builder user list"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/api/stats/v1/builder/user-list`</span>

#### **Limit Flow Rules**
10/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| lastId | `number` | false |  | Paginated query, starting ID |  |
| pageSize | `number` | false | 10 | Page size, max 100 |  |

**Response**

```json
{
  "code": 200,
  "msg": "Success.",
  "msgInfo": {
      "template": "Success.",
      "args": null,
      "code": null
  },
  "data": {
      "items": [{
                  "address": "0x17bdacf05b156786d28bc3876cb1d3adef7a5486",
                  "email": "user@example.com",   //email, may be empty
                  "totalBalance": "9994.8559",
                  "perpetualBalance": "9994.8559",
                  "spotBalance": "0",
                  "position": "26.4339"
              }],
      "nextId": "8878261469475",
      "hasMore": true
      }
  }
```
