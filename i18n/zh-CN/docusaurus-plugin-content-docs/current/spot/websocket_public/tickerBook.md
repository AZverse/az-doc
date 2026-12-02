---
title: "ticker盘口"
sidebar_position: 12
sidebar_label: "ticker盘口"
---

**请求**

语法: tickerbook@\{symbol\}

示例: tickerbook@btc\_usdt

速率: 实时

盘口最优价变化（仅买卖一价量）。`data.u` 为撮合 updateId。

**Response**

```json
{
    "ch": "tickerbook",                // 频道族
    "event": "tickerbook@btc_usdt",    // 订阅串
    "data": {
        "s": "btc_usdt",               // symbol
        "u": 128346,                   // 撮合 updateId
        "bp": "64000.5",               // 买一价
        "bq": "1.23",                  // 买一量
        "ap": "64001.0",               // 卖一价
        "aq": "0.88",                  // 卖一量
        "ts": 1657586700119            // 时间(ms)
    }
}
```
