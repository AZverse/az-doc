---
title: "全市場ticker"
sidebar_position: 13
sidebar_label: "全市場ticker"
---

**請求**

語法: tickers

（無 `@symbol` 後綴；全市場批量快照）

速率: 每 ~3s 推一幀全市場快照；訂閱即先發一幀。

`ch` 與 `event` 均爲 `tickers`；`data` 爲**數組**，每元素字段與單個 `ticker` 幀的 `data` 一致（無信封）。

**Response**

```json
{
    "ch": "tickers",
    "event": "tickers",
    "data": [
        {
            "s": "btc_usdt",
            "o": "30000",
            "c": "39000",
            "h": "38000",
            "l": "40000",
            "v": "4",
            "uv": "150000",
            "r": "-0.02",
            "bp": "38999",
            "bq": "1.2",
            "ap": "39001",
            "aq": "0.8",
            "ts": 1657586700119
        },
        {
            "s": "eth_usdt",
            "o": "...", "c": "...", "h": "...", "l": "...",
            "v": "...", "uv": "...", "r": "...",
            "bp": "...", "bq": "...", "ap": "...", "aq": "...",
            "ts": 1657586700119
        }
    ]
}
```
