---
title: "K線"
sidebar_position: 9
sidebar_label: "K線"
---

**請求**

&nbsp;

語法: kline\_\{interval\}@\{symbol\}

interval: 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 3d, 1w, 1M

示例: kline\_5m@btc\_usdt

速率: 實時

&nbsp;

信封 `ch` 爲族名 `kline`（不帶週期）；週期在 `event` 與 `data.i` 中。

**Response**

```json
{
    "ch": "kline",                 // 頻道族(不帶週期)
    "event": "kline_5m@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",           // symbol 交易對
        "p": "last",               // 價格類型(last)
        "o": "110096.3",           // open 開盤價
        "c": "109933.6",           // close 收盤價
        "h": "110164.4",           // high 最高價
        "l": "109654.6",           // low 最低價
        "v": "122187",             // 成交量(base)
        "uv": "1344027.60259",     // 成交額(quote)
        "i": "5m",                 // interval 間隔
        "t": 1761998400000         // 起始時間(ms)
    }
}
```
