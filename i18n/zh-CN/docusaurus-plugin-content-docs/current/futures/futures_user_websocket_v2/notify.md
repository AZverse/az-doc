---
title: "用户消息"
sidebar_position: 11
sidebar_label: "用户消息"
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
           "positionSize":"0.5",  // 持仓数量（标的币）
           "notifyType": "WARN"   // 通知类型:WARN:告警，即将被强平;PARTIAL:部分强平;LIQUIDATION:全部强平;ADL:自动减仓
    },
    "ts": 1731231231000
}
```
