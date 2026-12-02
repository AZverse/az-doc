---
title: "See User Info by Order ID"
sidebar_position: 5
sidebar_label: "See User Info by Order ID"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/slim`</span>

#### **Note**

For Market Makers Only

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `Long` | true | N/A | Order Id |  |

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
        "orderId": "17248809452176384",              //Order Id
        "orderClientIp": "127.0.0.1",              //Order Placing User IP
        "userWalletAddress": "0xDd3356f03xxxxx",   //Order Placing User Address
        "chainType": "ETHEREUM"                    //Chain Type
  }
}
```
