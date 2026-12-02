---
title: "根据订单id查询用户信息"
sidebar_position: 5
sidebar_label: "根据订单id查询用户信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/slim`</span>

#### **备注**

仅供做市商使用

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `Long` | true | N/A | 订单ID |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/az/future/trade/v1/order/slim");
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
        "orderId": "17248809452176384",              //订单ID
        "orderClientIp": "127.0.0.1",              //下单用户IP
        "userWalletAddress": "0xDd3356f03xxxxx",   //下单用户钱包地址
        "chainType": "ETHEREUM"                    //链类型
  }
}
```
