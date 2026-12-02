---
title: "推送报⽂格式"
sidebar_position: 4
sidebar_label: "推送报⽂格式"
---

推送帧为扁平结构，带 `ch` 标识频道、`data` 载荷、以及服务端时间戳 `ts`（epoch 毫秒）。`data` 内字段均为短键。

**格式**

```javascript
{
    "ch": "balance",   //频道
    "data": { },       //数据（短键）
    "ts": 1656043204763
}
```
