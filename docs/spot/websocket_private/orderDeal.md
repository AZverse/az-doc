---
title: "Order filled"
sidebar_position: 8
sidebar_label: "Order filled"
---

param

format: trade

eg: trade

**push**

```json
{
    "ch": "trade",
    "data": {
        "s": "btc_usdt",           //symbol
        "i": 6316559590087222000,  //tradeId
        "t": 1655992403617,        //time
        "oi": 6616559590087222666, //orderId
        "p": "43000",              //price
        "q": "0.21",               //quantity
        "v": "9030",               //quoteQty
        "b": true,                 //whether is buyerMaker or not
        "tm": 1,                   //1-taker 2-maker
        "rfq": false,              //whether is RFQ trade or not
        "ouid": 6216559590087220004 //opposite user id (prediction market maker only)
    },
    "ts": 1655992403617
}
```
