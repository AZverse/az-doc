---
title: "用戶業務系統間劃轉"
sidebar_position: 1
sidebar_label: "用戶業務系統間劃轉"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/balance/transfer`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| bizId | `string` | true |  | 唯一id 用作重複請求冪等。僅允許字母、數字、'-' 和 '_'（正則 ^[A-Za-z0-9-_]+$） | 最大長度爲128 |
| from | `enum` | true |  | 劃出業務賬戶。from 與 to 不能相同（FUND_015），取值越界報 FUND_021 | SPOT / FUTURES_U |
| to | `enum` | true |  | 劃入業務賬戶。from 與 to 不能相同（FUND_015），取值越界報 FUND_021 | SPOT / FUTURES_U |
| currency | `string` | true |  | 幣種名稱必須全部小寫（usdt，btc）。幣種不存在報 FUND_017 |  |
| amount | `bigDecimal` | true |  | 劃轉的數量。必須爲正數；末尾零會被去除，精度受幣種 maxPrecision 約束（下限 10） |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [],
  "result": 123456  //返回的劃轉唯一id 建議存儲用來對賬
}
```
