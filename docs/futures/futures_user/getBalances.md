---
title: "Get User's Funds Information"
sidebar_position: 4
sidebar_label: "Get User's Funds Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/list`</span>

#### **Limit Flow Rules**

200/s/apikey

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
  "msgInfo": "success",
  "returnCode": 0,
  "result": [
    {
        "coin": "usdt",                         //Currency
        "walletBalance": "5000019.09277742",    //Balance
        "openOrderMarginFrozen": "11.419247",   //Frozen order
        "isolatedMargin": "0",                  //Frozen isolated margin
        "crossedMargin": "19.62351083",         //Crossed Margin
        "availableBalance": "4999988.05001959", //Available balance
        "bonus": "0",                           //Bouns
        "bonusDisRate": "0.5",                  //Experience Fund Deduction Rate at Trigger
        "depositCoupon": "0",                   //Deposit coupon
        "openOrderFeeFrozen": "0",              //Frozen order fee
        "coupon": "0"                           //Coupon        
    }
  ]
}
```
