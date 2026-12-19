---
title: "錯誤代碼"
sidebar_position: 9
sidebar_label: "錯誤代碼"
---

| 狀態碼 | 錯誤信息 |
| --- | --- |
| 200 | 成功 |
| 400 | 請求錯誤（缺少 appKey / timestamp，或驗籤異常） |
| 401 | 需要登錄 |
| 403 | 禁止訪問（簽名無效 / 時間戳超出有效窗口 / IP 未配置白名單 / builder 非法 / API key 已被鎖定） |

`invalid signature` 及其他與簽名相關的回應，請參見[簽名常見錯誤](./signErrors.md)。
