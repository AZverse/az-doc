---
title: "最優價"
sidebar_position: 18
sidebar_label: "最優價"
---

**請求**

語法: best_price@\{symbol\}

示例: best_price@btc\_usdt

速率: 實時（直接來自撮合引擎）

最優買賣一價直接由撮合引擎串流下發（不經行情服務中轉）。字段名沿用撮合器的最優價載荷：`a`/`aa` = 賣一價 / 賣一量，`b`/`ba` = 買一價 / 買一量，`t` = 撮合時間。

**Response**

```json
{
    "ch": "best_price",              // 頻道族
    "event": "best_price@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",             // symbol
        "a": "64001.0",              // 賣一價
        "aa": "0.88",                // 賣一量
        "b": "64000.5",              // 買一價
        "ba": "1.23",                // 買一量
        "t": 1657586700119           // 撮合時間(ms)
    }
}
```
