---
title: "All prediction tickers"
sidebar_position: 16
sidebar_label: "All prediction tickers"
---

**request**

format: pred_tickers

(no `@symbol` suffix; batch snapshot of all prediction-market symbols)

rate: a batch snapshot every ~3s.

`ch` and `event` are both `pred_tickers`; `data` is an **array** whose elements have the same fields as a single `pred_ticker` frame's `data`.

**Response**

```json
{
    "ch": "pred_tickers",
    "event": "pred_tickers",
    "data": [
        {
            "s": "nvdabb_usdt",
            "bp": "0.62",
            "ap": "0.64",
            "c": "0.63"
        },
        {
            "s": "tslabb_usdt",
            "bp": "...",
            "ap": "...",
            "c": "..."
        }
    ]
}
```
