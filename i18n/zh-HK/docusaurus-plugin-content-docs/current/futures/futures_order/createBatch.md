---
title: "批量下單"
sidebar_position: 3
sidebar_label: "批量下單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v2/order/create-batch`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| (request body) | `array` | true | N/A | 請求體為 JSON 數組，每個元素為一筆訂單，字段與[下單](./create.md)接口一致 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": [
    {
      "clientOrderId": "abc123",   //自定義訂單id
      "orderId": "100001",         //訂單id
      "createState": 1             //創建狀態（1：成功）
    }
  ],
  "returnCode": 0
}
```
