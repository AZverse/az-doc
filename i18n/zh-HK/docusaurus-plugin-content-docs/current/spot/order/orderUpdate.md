---
title: "單筆改單（限價）"
sidebar_position: 5
sidebar_label: "單筆改單（限價）"
---

<span class="api-method api-put">PUT</span>

<span class="api-path">`/az/spot/order/{orderId}`</span>

#### **限流規則**
50/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `number` | true |  | 訂單號 |  |
| price | `number` | true |  | 價格 |  |
| quantity | `number` | true |  | 數量 |  |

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
    "modifyId": "407329711723834560",       //修改ID
    "clientModifyId": "16559590087220001"   //客戶端修改ID
  }
}
```
