---
title: "一鍵平倉"
sidebar_position: 12
sidebar_label: "一鍵平倉"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/user/v1/position/close-all`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對（不傳時平掉所有交易對的持倉） |  |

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

