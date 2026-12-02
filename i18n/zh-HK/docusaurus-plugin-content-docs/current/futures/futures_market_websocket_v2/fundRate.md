---
title: "資金費率"
sidebar_position: 17
sidebar_label: "資金費率"
---

**請求**

語法: fundrate@\{symbol\}

示例: fundrate@btc\_usdt

速率: 60s

`r` 爲資金費率（有預測值時採用預測費率）；`nt` 爲下次資金費時間（配置了資金費率排程時纔有）。

**Response**

```json
{
    "ch": "fundrate",              // 頻道族
    "event": "fundrate@btc_usdt",  // 訂閱串
    "data": {
        "s": "btc_usdt",           // symbol 交易對
        "r": "0.0001",             // 資金費率
        "t": 1655992403617,        // 時間(ms)
        "nt": 1655996003617        // 下次資金費時間(ms)
    }
}
```
