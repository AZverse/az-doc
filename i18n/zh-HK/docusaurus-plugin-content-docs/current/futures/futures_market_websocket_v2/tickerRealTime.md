---
title: "ticker"
sidebar_position: 12
sidebar_label: "ticker"
---

**請求**

語法: ticker@\{symbol\}

示例: ticker@btc\_usdt

速率: 實時

ticker 已吸收最優買賣一價量（`bp/bq/ap/aq`），無獨立 `agg_ticker` 頻道。合約 ticker 另帶 `ix`（指數價）與 `mx`（標記價）。

**Response**

```json
{
    "ch": "ticker",              // 頻道族
    "event": "ticker@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",         // symbol 交易對
        "o": "109927.8",         // open 第一筆
        "c": "109822.7",         // close 最後一筆(最新價)
        "h": "114308.1",         // high 最高價
        "l": "108600.0",         // low 最低價
        "v": "1877436",          // 成交量(base)
        "uv": "20640737.33039",  // 成交額(quote)
        "r": "-0.0009",          // 漲跌幅
        "bp": "109822.6",        // 買一價
        "bq": "1.2",             // 買一量
        "ap": "109822.8",        // 賣一價
        "aq": "0.8",             // 賣一量
        "ix": "109820.0",        // 指數價
        "mx": "109821.5",        // 標記價
        "ts": 1762007085988      // 時間(ms)
    }
}
```
