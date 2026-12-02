---
title: "單筆撤單"
sidebar_position: 3
sidebar_label: "單筆撤單"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/az/spot/order/{orderId}`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `number` | true |  | 訂單ID |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "orderId": "6216559590087220004",       //訂單ID
    "cancelId": "6216559590087220005",      //撤單ID
    "clientCancelId": "16559590087220001"   //客戶端撤單ID
  }
}
```
