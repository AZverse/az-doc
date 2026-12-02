---
title: "請求報文格式"
sidebar_position: 2
sidebar_label: "請求報文格式"
---

**訂閱**

```javascript
{
    "method": "subscribe",
    "params": [
        "ticker@btc_usdt",
        "depth@btc_usdt"
    ],
    "id": 1              //回調ID
}
```

**取消訂閱**

```javascript
{
    "method": "unsubscribe",
    "params": [
        "ticker@btc_usdt"
    ],
    "id": 2              //回調ID
}
```
