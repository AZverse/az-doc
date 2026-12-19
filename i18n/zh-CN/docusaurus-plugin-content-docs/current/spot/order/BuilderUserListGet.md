---
title: "builder用户列表查询"
sidebar_position: 13
sidebar_label: "builder用户列表查询"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/api/stats/v1/builder/user-list`</span>

#### **限流规则**
10/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| lastId | `number` | false |  | 分页查询，起始id |  |
| pageSize | `number` | false | 10 | 每页数量，最大 100 |  |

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
                  "email": "user@example.com",   //邮箱，可能为空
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
