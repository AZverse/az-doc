---
title: "預測行情 ticker"
sidebar_position: 15
sidebar_label: "預測行情 ticker"
---

**請求**

語法: pred_ticker@\{symbol\}

示例: pred_ticker@nvdabb\_usdt

速率: 實時

預測市場 ticker。僅對預測市場 symbol 有效（預測 symbol 不進入普通 `ticker` 頻道）。`bp`/`ap` 爲買賣一價，`c` 爲最新價。

**Response**

```json
{
    "ch": "pred_ticker",                // 頻道族
    "event": "pred_ticker@nvdabb_usdt", // 訂閱串
    "data": {
        "s": "nvdabb_usdt",             // symbol
        "bp": "0.62",                   // 買一價
        "ap": "0.64",                   // 賣一價
        "c": "0.63"                     // 最新價
    }
}
```
