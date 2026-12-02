---
title: "全部预测行情"
sidebar_position: 16
sidebar_label: "全部预测行情"
---

**请求**

语法: pred_tickers

（无 `@symbol` 后缀；全部预测市场 symbol 的批量快照）

速率: 每 ~3s 推一帧批量快照。

`ch` 与 `event` 均为 `pred_tickers`；`data` 为**数组**，每元素字段与单个 `pred_ticker` 帧的 `data` 一致。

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
