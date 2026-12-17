---
title: "Subscription parameters"
sidebar_position: 6
sidebar_label: "Subscription parameters"
---

**format**

`<type>@<symbol>` , where `<symbol>` is lowercase underscore (e.g. `btc_usdt`).

Examples: `ticker@btc_usdt` , `depth@btc_usdt` , `depth5@btc_usdt` , `depth10@btc_usdt` , `depth20@btc_usdt` , `depth50@btc_usdt` , `depth100@btc_usdt` , `rpi_depth@btc_usdt` , `rpi_depth20@btc_usdt` , `tickerbook@btc_usdt` , `deal@btc_usdt` , `kline_1m@btc_usdt` , `fundrate@btc_usdt` , `index_price@btc_usdt` , `mark_price@btc_usdt` , `best_price@btc_usdt` .

* Fixed-level depth supports levels `5 / 10 / 20 / 50 / 100`; the legacy form `depth@<symbol>,<level>` is also accepted and is normalized (e.g. `depth@btc_usdt,20`).

* Depth channels come in two kinds: `depth*` is the **non-RPI** book (RPI orders excluded), `rpi_depth*` is the **RPI** view (RPI orders included, each level `[price, total, nonRpi]`). RPI fixed-level channels support `rpi_depth5 / 10 / 20 / 50 / 100` and do not accept comma parameters. See [Limited depth (RPI)](./rpiLimitDepth.md) and [Incremental depth (RPI)](./rpiIncreDepth.md).

The full-market channel `tickers` has no `@symbol` suffix.
