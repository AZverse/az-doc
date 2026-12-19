---
title: "Get contract account assets"
sidebar_position: 1
sidebar_label: "Get contract account assets"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/compat/balance/list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| queryAccountId | `integer` | false | N/A | account id |  |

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
        "accountId": 500000000000, // account id
        "userId": 500000000000, // user id
        "coin": "usdt", // Currency
        "underlyingType": 2, // Coin standard, u standard
        "walletBalance": "2078.57264793", // Currency balance
        "openOrderMarginFrozen": "0", // Order frozen
        "isolatedMargin": "0", // Margin freeze
        "crossedMargin": "0", // Full margin freeze
        "amount": "2078.57264793", // Net asset balance
        "totalAmount": "2078.57264793", // Margin balance
        "convertBtcAmount": "0.03638940", // walletBalance wallet asset conversion BTC
        "convertUsdtAmount": "2078.5726", // walletBalance wallet asset conversion to USDT
        "profit": "0", // Profit and loss
        "notProfit": "0", // unrealized profit or loss
        "crossNotProfit": "0", // Crossed unrealized profit and loss (USDT equivalent)
        "bonus": "0", // Trial fee
        "equityBonus": "0", // Equity bonus balance (not included in amount)
        "coupon": "0", // Deduction
        "depositCoupon": "0", // Deposit coupon
        "marginBalance": "0", // Margin balance
        "openOrderFeeFrozen": "0" // Frozen open order fee
    }
 ],
  "returnCode": 0
}
```
