---
title: "响应报⽂格式"
sidebar_position: 3
sidebar_label: "响应报⽂格式"
---

订阅/取消订阅应答保持 `{id,code,msg}` 结构，但 `code` 现为 `200`=成功、`400`=失败（如未知 method、参数错误、或订阅现货域外的频道）。

**格式**

```javascript
{
    "id": "{id}",   //请求回调ID
    "code": 200,    //结果 200=成功;400=失败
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
