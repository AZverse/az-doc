---
title: "Message"
sidebar_position: 11
sidebar_label: "Message"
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
           "positionSize":"0.5",  // Position quantity (base coin)
           "notifyType": "WARN"   // Notification type:WARN:about to be liquidated;PARTIAL:partial liquidation;LIQUIDATION:liquidation;ADL:ADL
    },
    "ts": 1731231231000
}
```
