---
title: "訂單變動"
sidebar_position: 7
sidebar_label: "訂單變動"
---

param

語法: order

示例: order

**推送**

```json
{
    "ch": "order",
    "data": {
        "s": "btc_usdt",                // symbol 交易對
        "bc": "btc",                    // baseCurrency 標的幣種
        "qc": "usdt",                   // quoteCurrency 報價幣種
        "t": 1656043204763,             // time 發⽣時間
        "ct": 1656043204663,            // createTime 下單時間
        "i": "6216559590087220004",     // orderId 訂單號
        "ci": "test123",                // clientOrderId 客戶端訂單號
        "st": "PARTIALLY_FILLED",       // state 狀態 NEW/PARTIALLY_FILLED/FILLED/CANCELED/REJECTED/EXPIRED
        "sd": "BUY",                    // side 方向 BUY/SELL
        "tp": "LIMIT",                  // type 類型 LIMIT/MARKET
        "bt": "SPOT",                   // bizType 業務類型
        "oq": "4",                      // origQty 原始數量
        "oqq": "48000",                 // origQuoteQty 原始金額
        "eq": "2",                      // executedQty 已執⾏數量
        "lq": "2",                      // leavingQty 待執行數量
        "p": "4000",                    // price 價格
        "ap": "30000",                  // avgPrice 均價
        "f": "0.002"                    // fee 手續費
    },
    "ts": 1656043204763
}
```
