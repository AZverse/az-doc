---
title: "ticker"
sidebar_position: 11
sidebar_label: "ticker"
---

**請求**

語法: ticker@\{symbol\}

示例: ticker@btc\_usdt

速率: 實時

ticker 已吸收最優買賣一價量（`bp/bq/ap/aq`），無獨立 `agg_ticker` 頻道。現貨 ticker 不含 `ix`/`mx`（指數/標記價爲合約專屬）。

**Response**

```json
{
    "ch": "ticker",              // 頻道族
    "event": "ticker@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",         // symbol 交易對
        "o": "30000",            // open 第一筆
        "c": "39000",            // close 最後一筆(最新價)
        "h": "38000",            // high 最高價
        "l": "40000",            // low 最低價
        "v": "4",                // 成交量(base)
        "uv": "150000",          // 成交額(quote)
        "r": "-0.02",            // 漲跌幅
        "bp": "38999",           // 買一價
        "bq": "1.2",             // 買一量
        "ap": "39001",           // 賣一價
        "aq": "0.8",             // 賣一量
        "ts": 1657586700119      // 時間(ms)
    }
}
```
