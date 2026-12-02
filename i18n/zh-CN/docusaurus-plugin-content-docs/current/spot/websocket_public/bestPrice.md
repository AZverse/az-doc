---
title: "最优价"
sidebar_position: 14
sidebar_label: "最优价"
---

**请求**

语法: best_price@\{symbol\}

示例: best_price@btc\_usdt

速率: 实时（直接来自撮合引擎）

买卖一价量直接由撮合引擎推送（不经行情服务中转）。字段名沿用撮合的 best-price 载荷：`a`/`aa` = 卖一价 / 卖一量，`b`/`ba` = 买一价 / 买一量，`t` = 撮合时间。

**Response**

```json
{
    "ch": "best_price",              // 频道族
    "event": "best_price@btc_usdt",  // 订阅串
    "data": {
        "s": "btc_usdt",             // symbol
        "a": "64001.0",              // 卖一价
        "aa": "0.88",                // 卖一量
        "b": "64000.5",              // 买一价
        "ba": "1.23",                // 买一量
        "t": 1657586700119           // 撮合时间(ms)
    }
}
```
