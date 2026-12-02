---
title: "委託撤單"
sidebar_position: 15
sidebar_label: "委託撤單"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/az/spot/entrust-order/{entrustOrderId}`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| entrustOrderId | `number` | true |  | 委託訂單ID |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "orderId": "6216559590087220004",       //委託訂單ID
    "cancelId": "6216559590087220005",      //撤單ID
    "clientCancelId": "16559590087220001"   //客戶端撤單ID
  }
}
```
