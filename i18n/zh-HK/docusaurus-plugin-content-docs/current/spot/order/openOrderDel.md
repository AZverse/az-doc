---
title: "撤銷當前掛單"
sidebar_position: 9
sidebar_label: "撤銷當前掛單"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/spot/open-order`</span>

#### **限流規則**
10/s/apikey <br> 注意：參數以json形式放在body中

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易對，不傳代表所有 |  |
| bizType | `string` | false |  | 業務類型  SPOT-現貨, PREDICTION-預測市場 |  |
| side | `string` | false |  | BUY-買,SELL-賣 |  |
| mode | `string` | false | CMD | 撤單模式：CMD-按指令批量撤銷，ITERATOR-逐筆迭代撤銷 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {}   //ITERATOR 模式 result 爲 true/false（是否有訂單被撤銷）；CMD 模式無數據
}
```
