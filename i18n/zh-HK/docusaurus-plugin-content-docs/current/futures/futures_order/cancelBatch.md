---
title: "撤銷所有訂單"
sidebar_position: 7
sidebar_label: "撤銷所有訂單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/cancel-all`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `String` | true | N/A | 交易對（傳空字符串撤銷所有交易對訂單） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": true,
  "returnCode": 0
}
```
