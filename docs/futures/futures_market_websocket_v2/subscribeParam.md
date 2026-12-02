---
title: "Subscription parameters"
sidebar_position: 6
sidebar_label: "Subscription parameters"
---

**format**

`<type>@<symbol>` , where `<symbol>` is lowercase underscore (e.g. `btc_usdt`).

Examples: `ticker@btc_usdt` , `depth@btc_usdt` , `depth5@btc_usdt` , `depth10@btc_usdt` , `depth20@btc_usdt` , `depth50@btc_usdt` , `depth100@btc_usdt` , `tickerbook@btc_usdt` , `deal@btc_usdt` , `kline_1m@btc_usdt` , `fundrate@btc_usdt` , `index_price@btc_usdt` , `mark_price@btc_usdt` , `best_price@btc_usdt` .

* Fixed-level depth supports levels `5 / 10 / 20 / 50 / 100`; the legacy form `depth@<symbol>,<level>` is also accepted and is normalized (e.g. `depth@btc_usdt,20`).

The full-market channel `tickers` has no `@symbol` suffix.
