---
title: "Error Code"
sidebar_position: 9
sidebar_label: "Error Code"
---

| Status code | Error information |
| --- | --- |
| 200 | Success |
| 400 | Bad request (missing appKey / timestamp, or signature verification exception) |
| 401 | Login required |
| 403 | Forbidden (invalid signature / timestamp out of the valid window / IP not whitelisted / builder not authorized / API key locked) |

For `invalid signature` and other signature-related responses, see [Common Signature Errors](./signErrors.md).
