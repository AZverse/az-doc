---
title: "请求报文格式"
sidebar_position: 2
sidebar_label: "请求报文格式"
---

**param结构**

`params` 中每一项为纯频道名（不带 `@accountId` 后缀——账户由握手 token 解析得到）。

频道：`balance`、`order`、`trade`、`entrust`、`pred_position`。

**订阅**

```javascript
{
    "method": "subscribe", 
    "params": [
        "balance",
        "order"
    ], 
    "id": "{id}"
}
```

**取消订阅**

```javascript
{
    "method": "unsubscribe", 
    "params": [
        "balance",
        "order"
    ], 
    "id": "{id}"
}
```
