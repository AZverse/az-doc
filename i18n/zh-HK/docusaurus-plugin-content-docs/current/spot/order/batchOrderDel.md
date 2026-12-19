---
title: "批量撤單"
sidebar_position: 7
sidebar_label: "批量撤單"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/spot/batch-order`</span>

注意：參數以json形式放在body中

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| clientBatchId | `string` | false |  | 客戶端批次號 |  |
| orderIds | `array` | true |  | 1-300 個訂單ID，例：6216559590087220004,6216559590087220005 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {}
}
```
