---
title: "builder用戶列表查詢"
sidebar_position: 13
sidebar_label: "builder用戶列表查詢"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/api/stats/v1/builder/user-list`</span>

#### **限流規則**
10/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| lastId | `number` | false |  | 分頁查詢，起始id |  |
| pageSize | `number` | false | 10 | 每頁數量，最大 100 |  |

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
                  "email": "user@example.com",   //郵箱，可能爲空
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
