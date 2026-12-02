---
title: "指数价格"
sidebar_position: 15
sidebar_label: "指数价格"
---

**请求**

语法: index_price@\{symbol\}

示例: index_price@btc\_usdt

速率: 每秒一次（1000ms）

与其它频道一样使用统一 `{ch, event, data}` 信封（族 `ch` = `index_price`）；价格严格每秒下发。

**Response**

```json
{
    "ch": "index_price",                // 频道族
    "event": "index_price@btc_usdt",    // 订阅串
    "data": {
        "s": "btc_usdt",                // 交易对
        "p": "63601.87",                // 指数价
        "t": 1785221435078              // 时间戳
    }
}
```
