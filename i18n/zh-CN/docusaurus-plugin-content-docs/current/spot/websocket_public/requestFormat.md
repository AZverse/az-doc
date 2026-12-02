---
title: "请求报文格式"
sidebar_position: 2
sidebar_label: "请求报文格式"
---

**订阅**

```javascript
{
    "method": "subscribe",
    "params": [
        "ticker@btc_usdt",
        "depth@btc_usdt"
    ],
    "id": 1              //回调ID
}
```

**取消订阅**

```javascript
{
    "method": "unsubscribe",
    "params": [
        "ticker@btc_usdt"
    ],
    "id": 2              //回调ID
}
```
