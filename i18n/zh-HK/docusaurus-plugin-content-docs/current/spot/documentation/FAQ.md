---
title: "FAQ"
sidebar_position: 12
sidebar_label: "FAQ"
---

1.AUTH_105：服務器在校驗請求頭參數validate-timestamp(validTimeStamp)、validate-recvwindow（recvwindow）時，
需要符合以下規則：`|dealTimeStamp - validTimeStamp| < recvwindow`（dealTimeStamp 為請求被處理時的服務器時間，單位毫秒），否則就會返回AUTH_105，爲了避免此錯誤，建議validate-timestamp 設置爲請求發出的時間，以毫秒爲單位，validate-recvwindow設置的大一點

2.AUTH_103（簽名錯誤）：服務器簽名所用的字串與你的不同。請對照[簽名生成](./signSteps.md)和[簽名常見錯誤](./signErrors.md)檢查；其中的測試向量可讓你離線驗證程式碼。
