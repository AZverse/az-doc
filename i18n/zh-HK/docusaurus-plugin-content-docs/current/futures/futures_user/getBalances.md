---
title: "獲取用戶資金"
sidebar_position: 4
sidebar_label: "獲取用戶資金"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/list`</span>

#### **限流規則**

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
        "coin": "usdt",                         //幣種
        "walletBalance": "5000019.09277742",    //錢包餘額
        "openOrderMarginFrozen": "11.419247",   //訂單凍結
        "isolatedMargin": "0",                  //逐倉保證金凍結
        "crossedMargin": "19.62351083",         //全倉起始保證金
        "availableBalance": "4999988.05001959", //可用餘額
        "bonus": "0",                           //體驗金餘額
        "bonusDisRate": "0.5",                  //觸發時的體驗金抵扣率
        "depositCoupon": "0",                   //充值抵扣金
        "openOrderFeeFrozen": "0",              //訂單手續費凍結
        "coupon": "0"                           //抵扣金餘額        
    }
  ]
}
```
