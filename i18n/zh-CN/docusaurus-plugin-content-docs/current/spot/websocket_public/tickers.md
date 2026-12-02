---
title: "全市场ticker"
sidebar_position: 13
sidebar_label: "全市场ticker"
---

**请求**

语法: tickers

（无 `@symbol` 后缀；全市场批量快照）

速率: 每 ~3s 推一帧全市场快照；订阅即先发一帧。

`ch` 与 `event` 均为 `tickers`；`data` 为**数组**，每元素字段与单个 `ticker` 帧的 `data` 一致（无信封）。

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
