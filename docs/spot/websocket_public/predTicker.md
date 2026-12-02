---
title: "Prediction ticker"
sidebar_position: 15
sidebar_label: "Prediction ticker"
---

**request**

format: pred_ticker@\{symbol\}

eg: pred_ticker@nvdabb\_usdt

rate: real

Prediction-market ticker. Only valid for prediction-market symbols (a prediction symbol is excluded from the plain `ticker` channel). `bp`/`ap` are best bid/ask and `c` is the last price.

**Response**

```json
{
    "ch": "pred_ticker",                // channel family
    "event": "pred_ticker@nvdabb_usdt", // subscription string
    "data": {
        "s": "nvdabb_usdt",             // symbol
        "bp": "0.62",                   // bid one price
        "ap": "0.64",                   // ask one price
        "c": "0.63"                     // last price
    }
}
```
