---
title: "Response message format"
sidebar_position: 3
sidebar_label: "Response message format"
---

The subscribe / unsubscribe ack is a unified shell `{id, code, msg}`: `code` `200` with `msg` `"success"` on success, `code` `400` with a machine-readable `msg` token on failure (e.g. the server rejects the subscription while warm-up is not ready), and `code` `429` with `msg` `"rate_limited"` when inbound messages are throttled. The `id` echoes your request `id` **as a string** (e.g. a request `"id": 1` is acknowledged as `"id": "1"`; compare it as a string; omitted when the request carried none).

Error `msg` tokens: `bad_channel`, `not_ready`, `no_params`, `subscription_limit`, `not_owned`, `bad_request`, `unknown_method`, `rate_limited`.

**format**

```javascript
{
    "id": "1",        //call back ID (echoed)
    "code": 200,      //200 success / 400 bad request / 429 rate limited
    "msg": "success"  //"success" or a machine-readable token
}
```

**Response-success**

```json
{"id": "1", "code": 200, "msg": "success"}
```

**Response-error**

```json
{"id": "1", "code": 400, "msg": "bad_channel"}
```

**Response-rate-limited**

```json
{"code": 429, "msg": "rate_limited"}
```
