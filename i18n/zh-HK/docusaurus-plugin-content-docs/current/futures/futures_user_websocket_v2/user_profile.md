---
title: "用戶配置"
sidebar_position: 15
sidebar_label: "用戶配置"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "user_profile"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "user_profile",
    "data": {
            "leverageMode": 1,               // 槓桿模式
            "positionTypeAllSymbol": true,   // 倉位類型是否應用於所有交易對
            "positionType": "ISOLATED",      // 倉位類型:CROSSED;ISOLATED（未設置時爲null）
            "updateTime": 1731231231000      // 更新時間(ms)
       },
    "ts": 1731231231000
}
```
