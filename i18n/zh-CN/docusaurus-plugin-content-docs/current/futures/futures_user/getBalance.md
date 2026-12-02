---
title: "获取用户单币种资金"
sidebar_position: 3
sidebar_label: "获取用户单币种资金"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/detail`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| coin | `string` | true | N/A | 币种 |  |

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
    "availableBalance": 0,      //可用余额
    "coin": "",                 //币种
    "isolatedMargin": 0,        //逐仓保证金冻结
    "openOrderMarginFrozen": 0, //订单冻结
    "crossedMargin": 0,         //全仓起始保证金
    "bonus": 0,                 //体验金余额
    "coupon": 0,                //抵扣金余额
    "depositCoupon": 0,         //充值抵扣金
    "openOrderFeeFrozen": 0,    //订单手续费冻结
    "bonusDisRate": 0,          //触发时的体验金抵扣率
    "walletBalance": 0          //钱包余额
  },
  "returnCode": 0
}
```
