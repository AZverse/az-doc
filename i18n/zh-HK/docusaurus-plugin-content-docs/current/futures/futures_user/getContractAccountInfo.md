---
title: "獲取合約賬戶資產"
sidebar_position: 1
sidebar_label: "獲取合約賬戶資產"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/compat/balance/list`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| queryAccountId | `integer` | false | N/A | 賬戶id |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
        "accountId": 500000000000, // 賬戶id
        "userId": 500000000000, // 用戶id
        "coin": "usdt", // 幣種
        "underlyingType": 2, // 幣本位，u本位
        "walletBalance": "2078.57264793", // 幣種餘額
        "openOrderMarginFrozen": "0", // 訂單凍結
        "isolatedMargin": "0", // 保證金凍結
        "crossedMargin": "0", // 全倉保證金凍結
        "amount": "2078.57264793", // 淨資產餘額
        "totalAmount": "2078.57264793", // 保證金餘額
        "convertBtcAmount": "0.03638940", // walletBalance錢包資產折算 BTC
        "convertUsdtAmount": "2078.5726", // walletBalance錢包資產折算 USDT
        "profit": "0", // 已盈虧
        "notProfit": "0", // 未實現盈虧
        "crossNotProfit": "0", // 全倉未實現盈虧（USDT 等值）
        "bonus": "0", // 體驗金
        "equityBonus": "0", // 權益金餘額（不計入淨資產餘額）
        "coupon": "0", // 抵扣金
        "depositCoupon": "0", // 儲值券
        "marginBalance": "0", // 保證金餘額
        "openOrderFeeFrozen": "0" // 訂單手續費凍結
    }
 ],
  "returnCode": 0
```
