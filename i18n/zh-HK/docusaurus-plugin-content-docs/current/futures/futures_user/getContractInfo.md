---
title: "獲取賬戶相關信息"
sidebar_position: 1
sidebar_label: "獲取賬戶相關信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/account/info`</span>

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
  "msgInfo": "",
  "result": {
    "accountId": 0, //帳戶id
    "allowOpenPosition": false, //是否可開倉
    "allowTrade": false, //是否可以交易
    "allowTransfer": false, //是否可以劃轉
    "openTime": "", //開通時間
    "state": 0, //用戶狀態
    "userId": 0, //用戶id
    "userGroupId": 0 //用戶組id
  },
  "returnCode": 0
}
```
