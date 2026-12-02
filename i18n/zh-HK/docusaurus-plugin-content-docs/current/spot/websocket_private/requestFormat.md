---
title: "請求報文格式"
sidebar_position: 2
sidebar_label: "請求報文格式"
---

**param結構**

`params` 中每一項爲純頻道名（不帶 `@accountId` 後綴——賬戶由握手 token 解析得到）。

頻道：`balance`、`order`、`trade`、`entrust`、`pred_position`。

**訂閱**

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

**取消訂閱**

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
