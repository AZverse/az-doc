---
title: "撤銷訂單"
sidebar_position: 6
sidebar_label: "撤銷訂單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/order/cancel`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `Long` | false | N/A | 訂單id（orderId 與 clientOrderId 至少傳一個） |  |
| clientOrderId | `string` | false | N/A | 自定義訂單id（orderId 與 clientOrderId 至少傳一個） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": "554853671570656384", //訂單id
  "returnCode": 0
}
```
