---
title: "Request message format"
sidebar_position: 2
sidebar_label: "Request message format"
---

**subscribe**

```javascript
{
    "method": "subscribe",
    "params": [
        "ticker@btc_usdt",
        "depth@btc_usdt"
    ],
    "id": 1              //call back ID
}
```

**unsubscribe**

```javascript
{
    "method": "unsubscribe",
    "params": [
        "ticker@btc_usdt"
    ],
    "id": 2              //call back ID
}
```
