---
title: "Get User's Fund Information (Maker)"
sidebar_position: 19
sidebar_label: "Get User's Fund Information (Maker)"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/balance`</span>

#### **Note**

For Market Makers Only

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
  "result": {
        "coin": "usdt",                     //Currency
        "walletBalance": "996502.4870303",  //Balance
        "openOrderMarginFrozen": "0",       //Frozen order
        "isolatedMargin": "0",              //Frozen isolated margin
        "crossedMargin": "10703.640957",    //Crossed Margin
        "availableBalance": "985798.8460733",  //Available balance
        "openOrderFeeFrozen": "0"        
  }
}
```
