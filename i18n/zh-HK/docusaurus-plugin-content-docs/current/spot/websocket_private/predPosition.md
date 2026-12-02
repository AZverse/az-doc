---
title: "預測市場持倉變動"
sidebar_position: 9
sidebar_label: "預測市場持倉變動"
---

param

語法: pred_position

示例: pred_position

現貨專有頻道。推送某個預測市場的持倉，同時攜帶 YES 與 NO 兩腿。均價爲 0 的一腿以 `null` 下發。

**推送**

```json
{
    "ch": "pred_position",
    "data": {
        "a": 214628532255,    // accountId 賬號
        "m": 100123,          // marketId 市場ID
        "s": "nvdabb_usdt",   // symbol 交易對
        "t": 1656043204763,   // updatedTime 更新時間
        "yq": "10",           // YES 持倉數量
        "nq": "5",            // NO 持倉數量
        "fy": "1",            // YES 凍結數量
        "fn": "0",            // NO 凍結數量
        "yap": "0.62",        // YES 成交均價（爲 0 時 null）
        "nap": "0.38",        // NO 成交均價（爲 0 時 null）
        "ycb": "6.2",         // YES 持倉成本
        "ncb": "1.9"          // NO 持倉成本
    },
    "ts": 1656043204763
}
```
