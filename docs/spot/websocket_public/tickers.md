---
title: "All market tickers"
sidebar_position: 13
sidebar_label: "All market tickers"
---

**request**

format: tickers

(no `@symbol` suffix; full-market batch snapshot)

rate: a full-market snapshot every ~3s; one frame is pushed immediately on subscribe.

`ch` and `event` are both `tickers`; `data` is an **array** whose elements have the same fields as a single `ticker` frame's `data` (without the envelope).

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
