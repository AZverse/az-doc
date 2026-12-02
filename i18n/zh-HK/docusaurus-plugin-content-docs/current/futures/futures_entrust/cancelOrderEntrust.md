---
title: "撤銷委託（限價/市價/計劃）"
sidebar_position: 27
sidebar_label: "撤銷委託（限價/市價/計劃）"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order-entrust/cancel`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| type | `string` | true | N/A | 類型：ORDER(限價和市價委託);ENTRUST(計劃委託) | ORDER;ENTRUST |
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
