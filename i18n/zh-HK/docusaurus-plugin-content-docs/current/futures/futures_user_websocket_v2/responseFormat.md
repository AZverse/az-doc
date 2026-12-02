---
title: "響應報文格式"
sidebar_position: 3
sidebar_label: "響應報文格式"
---

訂閱 / 取消訂閱的應答成功時爲 `{"id":"{id}","code":200,"msg":"success"}`。

失敗時 `code` 爲：

* `400` —— 請求錯誤（參數非法、未知 method、未知頻道，或該頻道不允許在當前域訂閱）；
* `429` —— 被限流（入站消息速率或連接數超限）。

token 無效 / 過期**不會**在 in-band 返回：握手直接被 HTTP 401 拒絕並關閉連接，此時尚未交換任何 WebSocket 幀。

**響應報文格式**

```javascript
{
    "id": "{id}",   //請求回調ID
    "code": 200,    //結果 200=成功;400=請求錯誤;429=被限流
    "msg": ""
}
```

**Response-成功**

```json
{"id":"123", "code": 200, "msg": "success"}
```

**Response-錯誤**

```json
{"id":"123", "code": 400, "msg": "unknown channel: xxx"}
```
