---
title: "Get User's Single Currency Fund Information"
sidebar_position: 3
sidebar_label: "Get User's Single Currency Fund Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/detail`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| coin | `string` | true | N/A | Currency |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/user/v1/getMarketConfig");
	System.out.println(text);
}
```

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
    "coupon": 0,                //Coupon
    "depositCoupon": 0,         //Deposit coupon
    "openOrderFeeFrozen": 0,    //Frozen order fee
    "bonusDisRate": 0,          //Experience Fund Deduction Rate at Trigger
    "walletBalance": 0          //Balance
  },
  "returnCode": 0
}
```
