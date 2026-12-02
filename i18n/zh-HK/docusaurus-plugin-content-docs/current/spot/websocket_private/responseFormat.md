---
title: "響應報⽂格式"
sidebar_position: 3
sidebar_label: "響應報⽂格式"
---

訂閱/取消訂閱應答保持 `{id,code,msg}` 結構，但 `code` 現爲 `200`=成功、`400`=失敗（如未知 method、參數錯誤、或訂閱現貨域外的頻道）。

**格式**

```javascript
{
    "id": "{id}",   //請求回調ID
    "code": 200,    //結果 200=成功;400=失敗
    "msg": "success"
}
```

**Response-success**

```json
{"id": "1", "code": 200, "msg": "success"}
```

**Response-error**

```json
{"id": "1", "code": 400, "msg": "invalid param"}
```
