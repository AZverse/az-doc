---
title: "撤銷所有委託（限價/市價/計劃）"
sidebar_position: 28
sidebar_label: "撤銷所有委託（限價/市價/計劃）"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order-entrust/cancel-all`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對，例如btc_usdt（不傳時撤銷所有交易對委託） |  |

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
