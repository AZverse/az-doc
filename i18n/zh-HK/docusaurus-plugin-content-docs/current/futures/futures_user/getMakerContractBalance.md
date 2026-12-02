---
title: "獲取用戶資產信息（做市商）"
sidebar_position: 19
sidebar_label: "獲取用戶資產信息（做市商）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/balance`</span>

#### **備註**

僅供做市商使用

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
  "result": {
            "coin": "usdt",                     //幣種
            "walletBalance": "996502.4870303",  //錢包餘額
            "openOrderMarginFrozen": "0",       //開倉佔用保證金
            "isolatedMargin": "0",
            "crossedMargin": "10703.640957",    //全倉佔用保證金
            "availableBalance": "985798.8460733",  //可用餘額
            "openOrderFeeFrozen": "0"   
  }
}
```
