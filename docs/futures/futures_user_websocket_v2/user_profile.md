---
title: "User profile"
sidebar_position: 15
sidebar_label: "User profile"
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
            "leverageMode": 1,               // Leverage mode
            "positionTypeAllSymbol": true,   // Whether the position type applies to all symbols
            "positionType": "ISOLATED",      // Position type:CROSSED;ISOLATED (null when unset)
            "updateTime": 1731231231000      // Update time (ms)
       },
    "ts": 1731231231000
}
```
