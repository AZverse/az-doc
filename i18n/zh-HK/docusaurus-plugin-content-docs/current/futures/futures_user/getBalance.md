---
title: "獲取用戶單幣種資金"
sidebar_position: 3
sidebar_label: "獲取用戶單幣種資金"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/detail`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| coin | `string` | true | N/A | 幣種 |  |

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
    "availableBalance": 0,      //可用餘額
    "coin": "",                 //幣種
    "isolatedMargin": 0,        //逐倉保證金凍結
    "openOrderMarginFrozen": 0, //訂單凍結
    "crossedMargin": 0,         //全倉起始保證金
    "bonus": 0,                 //體驗金餘額
    "coupon": 0,                //抵扣金餘額
    "depositCoupon": 0,         //充值抵扣金
    "openOrderFeeFrozen": 0,    //訂單手續費凍結
    "bonusDisRate": 0,          //觸發時的體驗金抵扣率
    "walletBalance": 0          //錢包餘額
  },
  "returnCode": 0
}
```
