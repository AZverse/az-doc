---
title: "餘額變動"
sidebar_position: 5
sidebar_label: "餘額變動"
---

param

語法: balance

示例: balance

**推送**

```json
{
    "ch": "balance",
    "data": {
        "a": "123",           // accountId 賬號
        "t": 1656043204763,   // time 發⽣時間
        "c": "btc",           // currency 幣種
        "b": "123",           // balance 全部現貨資產
        "f": "11",            // frozen 凍結資產
        "z": "SPOT",          // bizType 業務類型[SPOT]
        "s": "btc_usdt"       // symbol 交易市場
    },
    "ts": 1656043204763
}
```
