---
title: "资金费率"
sidebar_position: 17
sidebar_label: "资金费率"
---

**请求**

语法: fundrate@\{symbol\}

示例: fundrate@btc\_usdt

速率: 60s

`r` 为资金费率（有预测费率时使用预测值）；`nt` 为下次资金费时间（配置了资金费率计划时才有）。

**Response**

```json
{
    "ch": "fundrate",              // 频道族
    "event": "fundrate@btc_usdt",  // 订阅串
    "data": {
        "s": "btc_usdt",           // symbol 交易对
        "r": "0.0001",             // 资金费率
        "t": 1655992403617,        // 时间(ms)
        "nt": 1655996003617        // 下次资金费时间(ms)
    }
}
```
