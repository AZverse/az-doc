---
title: "訂單成交"
sidebar_position: 8
sidebar_label: "訂單成交"
---

param

語法: trade

示例: trade

**推送**

```json
{
    "ch": "trade",
    "data": {
        "s": "btc_usdt",           //symbol
        "i": 6316559590087222000,  //成交id
        "t": 1655992403617,        //時間
        "oi": 6616559590087222666, //訂單id
        "p": "43000",              //價格
        "q": "0.21",               //數量
        "v": "9030",               //金額
        "b": true,                 //是否是buyerMaker
        "tm": 1,                   //1-taker 2-maker
        "rfq": false,              //是否爲 RFQ 成交
        "ouid": 6216559590087220004 //對手方 userId（僅預測市場 maker 可見）
    },
    "ts": 1655992403617
}
```
