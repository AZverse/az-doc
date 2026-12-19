---
title: "Get User's Single Currency Fund Information"
sidebar_position: 3
sidebar_label: "Get User's Single Currency Fund Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/balance/detail`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| coin | `string` | true | N/A | Currency |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "availableBalance": 0,      //Available balance
    "coin": "",                 //Currency
    "isolatedMargin": 0,        //Frozen isolated margin
    "openOrderMarginFrozen": 0, //Frozen order
    "crossedMargin": 0,         //Crossed Margin
    "bonus": 0,                 //Bouns
    "equityBonus": 0,          //Equity bonus balance (not included in availableBalance)
    "coupon": 0,                //Deprecated, always 0
    "depositCoupon": 0,         //Deposit coupon
    "openOrderFeeFrozen": 0,    //Frozen order fee
    "bonusDisRate": 0,          //Deprecated, always 0
    "walletBalance": 0          //Balance
  },
  "returnCode": 0
}
```
