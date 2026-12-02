---
title: "K線"
sidebar_position: 8
sidebar_label: "K線"
---

**請求**

&nbsp;

語法: kline\_\{interval\}@\{symbol\}

interval: 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 2d, 3d, 1w, 1M

示例: kline\_5m@btc\_usdt

速率: 實時

&nbsp;

信封 `ch` 爲族名 `kline`（不帶週期）；週期在 `event` 與 `data.i`。

**Response**

```json
{
    "ch": "kline",                 // 頻道族(不帶週期)
    "event": "kline_5m@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",           // symbol 交易對
        "p": "last",               // 價格類型(現貨恆爲 last)
        "o": "44000",              // open 開盤價
        "c": "50000",              // close 收盤價
        "h": "52000",              // high 最高價
        "l": "36000",              // low 最低價
        "v": "34.2",               // 成交量(base)
        "uv": "230000",            // 成交額(quote)
        "i": "5m",                 // interval 間隔
        "t": 1656043200000         // 起始時間(ms)
    }
}
```
