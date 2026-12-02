---
title: "获取用户资产信息（做市商）"
sidebar_position: 19
sidebar_label: "获取用户资产信息（做市商）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/balance`</span>

#### **备注**

仅供做市商使用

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
  "result": {
            "coin": "usdt",                     //币种
            "walletBalance": "996502.4870303",  //钱包余额
            "openOrderMarginFrozen": "0",       //开仓占用保证金
            "isolatedMargin": "0",
            "crossedMargin": "10703.640957",    //全仓占用保证金
            "availableBalance": "985798.8460733",  //可用余额
            "openOrderFeeFrozen": "0"   
  }
}
```
