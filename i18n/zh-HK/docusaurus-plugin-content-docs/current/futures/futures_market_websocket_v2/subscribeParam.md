---
title: "訂閱參數"
sidebar_position: 6
sidebar_label: "訂閱參數"
---

**結構**

`<type>@<symbol>` ，其中 `<symbol>` 用小寫下劃線（如 `btc_usdt`）。

示例：`ticker@btc_usdt` 、`depth@btc_usdt` 、`depth5@btc_usdt` 、`depth10@btc_usdt` 、`depth20@btc_usdt` 、`depth50@btc_usdt` 、`depth100@btc_usdt` 、`tickerbook@btc_usdt` 、`deal@btc_usdt` 、`kline_1m@btc_usdt` 、`fundrate@btc_usdt` 、`index_price@btc_usdt` 、`mark_price@btc_usdt` 、`best_price@btc_usdt` 。

* 定檔深度支持檔位 `5 / 10 / 20 / 50 / 100`；亦接受並歸一舊格式 `depth@<symbol>,<level>`（如 `depth@btc_usdt,20`）。

全市場頻道 `tickers` 無 `@symbol` 後綴。
