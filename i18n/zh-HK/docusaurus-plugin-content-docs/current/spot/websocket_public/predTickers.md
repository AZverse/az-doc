---
title: "全部預測行情"
sidebar_position: 16
sidebar_label: "全部預測行情"
---

**請求**

語法: pred_tickers

（無 `@symbol` 後綴；全部預測市場 symbol 的批量快照）

速率: 每 ~3s 推一幀批量快照。

`ch` 與 `event` 均爲 `pred_tickers`；`data` 爲**數組**，每元素字段與單個 `pred_ticker` 幀的 `data` 一致。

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
