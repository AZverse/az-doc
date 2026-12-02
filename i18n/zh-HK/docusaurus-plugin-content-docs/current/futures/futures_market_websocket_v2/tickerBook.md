---
title: "ticker盤口"
sidebar_position: 12
sidebar_label: "ticker盤口"
---

**請求**

語法: tickerbook@\{symbol\}

示例: tickerbook@btc\_usdt

速率: 實時

盤口最優價變化（僅買賣一價量）。`data.u` 爲撮合 updateId。

**Response**

```json
{
    "ch": "tickerbook",                // 頻道族
    "event": "tickerbook@btc_usdt",    // 訂閱串
    "data": {
        "s": "btc_usdt",               // symbol
        "u": 128346,                   // 撮合 updateId
        "bp": "64000.5",               // 買一價
        "bq": "1.23",                  // 買一量
        "ap": "64001.0",               // 賣一價
        "aq": "0.88",                  // 賣一量
        "ts": 1657586700119            // 時間(ms)
    }
}
```
