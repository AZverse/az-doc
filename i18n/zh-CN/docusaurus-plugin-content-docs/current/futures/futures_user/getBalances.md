---
title: "获取用户资金"
sidebar_position: 4
sidebar_label: "获取用户资金"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/list`</span>

#### **限流规则**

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
        "coin": "usdt",                         //币种
        "walletBalance": "5000019.09277742",    //钱包余额
        "openOrderMarginFrozen": "11.419247",   //订单冻结
        "isolatedMargin": "0",                  //逐仓保证金冻结
        "crossedMargin": "19.62351083",         //全仓起始保证金
        "availableBalance": "4999988.05001959", //可用余额
        "bonus": "0",                           //体验金余额
        "bonusDisRate": "0.5",                  //触发时的体验金抵扣率
        "depositCoupon": "0",                   //充值抵扣金
        "openOrderFeeFrozen": "0",              //订单手续费冻结
        "coupon": "0"                           //抵扣金余额        
    }
  ]
}
```
