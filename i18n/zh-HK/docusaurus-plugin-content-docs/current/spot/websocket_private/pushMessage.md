---
title: "推送報⽂格式"
sidebar_position: 4
sidebar_label: "推送報⽂格式"
---

推送幀爲扁平結構，帶 `ch` 標識頻道、`data` 載荷、以及服務端時間戳 `ts`（epoch 毫秒）。`data` 內字段均爲短鍵。

**格式**

```javascript
{
    "ch": "balance",   //頻道
    "data": { },       //數據（短鍵）
    "ts": 1656043204763
}
```
