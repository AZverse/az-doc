---
title: "響應報文格式"
sidebar_position: 3
sidebar_label: "響應報文格式"
---

訂閱 / 取消訂閱應答爲統一外殼 `{id, code, msg}`：成功時 `code` 爲 `200`、`msg` 爲 `"success"`；失敗時 `code` 爲 `400`、`msg` 爲機器可讀的 token（例如服務端在 warm-up 未就緒時拒絕訂閱）；入站消息被限流時 `code` 爲 `429`、`msg` 爲 `"rate_limited"`。`id` 以**字符串**形式回顯你請求的 `id`（如請求 `"id": 1` 的應答爲 `"id": "1"`，請按字符串比較；請求未帶時省略）。

錯誤 `msg` token：`bad_channel`、`not_ready`、`no_params`、`subscription_limit`、`not_owned`、`bad_request`、`unknown_method`、`rate_limited`。

**格式**

```javascript
{
    "id": "1",        //回調ID(回顯)
    "code": 200,      //200 成功 / 400 錯誤請求 / 429 限流
    "msg": "success"  //"success" 或機器可讀 token
}
```

**Response-成功**

```json
{"id": "1", "code": 200, "msg": "success"}
```

**Response-失敗**

```json
{"id": "1", "code": 400, "msg": "bad_channel"}
```

**Response-限流**

```json
{"code": 429, "msg": "rate_limited"}
```
