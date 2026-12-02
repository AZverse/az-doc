---
title: "請求報文格式"
sidebar_position: 2
sidebar_label: "請求報文格式"
---

subscribe:
```js
  {
   "method": "SUBSCRIBE/UNSUBSCRIBE",
   "params": [
          "order",
          "trade",
          "balance",
          "position",
          "notify",
          "entrust",
          "profit",
          "track_entrust",
          "user_profile",
          "plan_reverse_entrust"
        ],
   "id": "{id}"    //用戶自己定義
   }
```

頻道名爲純名稱（無 `@listenKey` 後綴）。token 在握手階段攜帶（見基本信息），不作爲訂閱參數。

**取消訂閱**

```javascript
{
    "method": "unsubscribe", 
    "params": [
        "order"
    ], 
    "id": "{id}"   //回調ID
}
```

**Response**

```json
{"method":"SUBSCRIBE",
 "params":["order","position"],
 "id":"test1"
}
```
