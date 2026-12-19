---
title: "获取合约账户资产"
sidebar_position: 1
sidebar_label: "获取合约账户资产"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/compat/balance/list`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| queryAccountId | `integer` | false | N/A | 账户id |  |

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
        "accountId": 500000000000, // 账户id
        "userId": 500000000000, // 用户id
        "coin": "usdt", // 币种
        "underlyingType": 2, // 币本位，u本位
        "walletBalance": "2078.57264793", // 币种余额
        "openOrderMarginFrozen": "0", // 订单冻结
        "isolatedMargin": "0", // 保证金冻结
        "crossedMargin": "0", // 全仓保证金冻结
        "amount": "2078.57264793", // 净资产余额
        "totalAmount": "2078.57264793", // 保证金余额
        "convertBtcAmount": "0.03638940", // walletBalance钱包资产折算 BTC
        "convertUsdtAmount": "2078.5726", // walletBalance钱包资产折算 USDT
        "profit": "0", // 已盈亏
        "notProfit": "0", // 未实现盈亏
        "crossNotProfit": "0", // 全仓未实现盈亏（USDT 等值）
        "bonus": "0", // 体验金
        "equityBonus": "0", // 权益金余额（不计入净资产余额）
        "coupon": "0", // 抵扣金
        "depositCoupon": "0", // 储值券
        "marginBalance": "0", // 保证金余额
        "openOrderFeeFrozen": "0" // 订单手续费冻结
    }
 ],
  "returnCode": 0
```
