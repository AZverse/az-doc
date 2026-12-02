---
title: "接口的基本信息"
sidebar_position: 2
sidebar_label: "接口的基本信息"
---

鑑於延遲高和穩定性差等原因，不建議通過代理的方式訪問API。

GET請求參數放入query Params中，POST請求參數放入request body中

請求頭 Content-Type 請設置爲 `application/json`（推薦）或 `application/x-www-form-urlencoded`。兩種情況下，請求體都按實際發送的原樣簽名，詳見[簽名生成](./signSteps.md)。不支援 `multipart/form-data`。

除了接口本身所需的參數外，簽名 signature 需通過請求頭 `validate-signature` 傳遞（不放在 query Params 或 request body 中）， 不需要傳遞簽名參數的接口會額外說明。
