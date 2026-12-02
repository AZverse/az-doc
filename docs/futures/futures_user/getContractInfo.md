---
title: "Get Account Related Information"
sidebar_position: 1
sidebar_label: "Get Account Related Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/account/info`</span>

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
  "msgInfo": "",
  "result": {
    "accountId": 0, //Account ID
    "allowOpenPosition": false, //Is it possible to open position
    "allowTrade": false, //Is it possible to trade
    "allowTransfer": false, //Is it possible to transfer
    "openTime": "", //Opening time
    "state": 0, //User status
    "userId": 0, //User ID
    "userGroupId": 0 //User group ID
  },
  "returnCode": 0
}
```
