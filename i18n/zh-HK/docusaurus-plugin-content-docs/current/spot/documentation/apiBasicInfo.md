---
title: "接口的基本信息"
sidebar_position: 2
sidebar_label: "接口的基本信息"
---

鑑於延遲高和穩定性差等原因，不建議通過代理的方式訪問API。

GET請求參數放入query Params中，POST請求參數放入request body中

請求頭信息請設置爲：Content-Type=application/json

對於/public以外開頭的請求，需要對請求報文進行簽名
