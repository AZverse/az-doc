---
title: "获取账户相关信息"
sidebar_position: 1
sidebar_label: "获取账户相关信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/account/info`</span>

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
  "msgInfo": "",
  "result": {
    "accountId": 0, //帐户id
    "allowOpenPosition": false, //是否可开仓
    "allowTrade": false, //是否可以交易
    "allowTransfer": false, //是否可以划转
    "openTime": "", //开通时间
    "state": 0, //用户状态
    "userId": 0, //用户id
    "userGroupId": 0 //用户组id
  },
  "returnCode": 0
}
```
