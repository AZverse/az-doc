---
title: "用戶消息"
sidebar_position: 11
sidebar_label: "用戶消息"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "notify"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "notify",
    "data": {
           "symbol":"btc_usdt",
           "positionType": "ISOLATED",
           "positionSide": "LONG",
           "positionSize":"0.5",  // 持倉數量（標的幣）
           "notifyType": "WARN"   // 通知類型:WARN:告警，即將被強平;PARTIAL:部分強平;LIQUIDATION:全部強平;ADL:自動減倉
    },
    "ts": 1731231231000
}
```
