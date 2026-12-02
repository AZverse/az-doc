---
title: "根據訂單id查詢用戶信息"
sidebar_position: 5
sidebar_label: "根據訂單id查詢用戶信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/slim`</span>

#### **備註**

僅供做市商使用

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `Long` | true | N/A | 訂單ID |  |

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
        "orderId": "17248809452176384",              //訂單ID
        "orderClientIp": "127.0.0.1",              //下單用戶IP
        "userWalletAddress": "0xDd3356f03xxxxx",   //下單用戶錢包地址
        "chainType": "ETHEREUM"                    //鏈類型
  }
}
```
