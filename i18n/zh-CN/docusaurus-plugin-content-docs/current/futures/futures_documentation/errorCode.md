---
title: "错误代码"
sidebar_position: 9
sidebar_label: "错误代码"
---

| 状态码 | 错误信息 |
| --- | --- |
| 200 | 成功 |
| 400 | 请求错误（缺少 appKey / timestamp，或验签异常） |
| 401 | 需要登录 |
| 403 | 禁止访问（签名无效 / 时间戳超出有效窗口 / IP 未配置白名单 / builder 非法 / API key 已被锁定） |

`invalid signature` 及其他与签名相关的响应，请参见[签名常见错误](./signErrors.md)。
