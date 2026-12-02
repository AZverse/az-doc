---
title: "余额变动"
sidebar_position: 5
sidebar_label: "余额变动"
---

param

语法: balance

示例: balance

**推送**

```json
{
    "ch": "balance",
    "data": {
        "a": "123",           // accountId 账号
        "t": 1656043204763,   // time 发⽣时间
        "c": "btc",           // currency 币种
        "b": "123",           // balance 全部现货资产
        "f": "11",            // frozen 冻结资产
        "z": "SPOT",          // bizType 业务类型[SPOT]
        "s": "btc_usdt"       // symbol 交易市场
    },
    "ts": 1656043204763
}
```
