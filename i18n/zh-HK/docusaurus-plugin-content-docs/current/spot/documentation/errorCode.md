---
title: "響應代碼"
sidebar_position: 9
sidebar_label: "響應代碼"
---

| httpStatus | 描述 |
| --- | --- |
| 200 | 請求成功，請進一步查看rc、mc部分 |
| 404 | 接口不存在 |
| 429 | 請求過於頻繁，請按照限速要求，控制請求速率 |
| 500 | 服務異常 |
| 502 | 網關異常 |
| 503 | 服務不可用，請稍後重試 |


| rc | return Code |
| --- | --- |
| 0 | 業務成功 |
| 1 | 業務失敗 |


| mc | message code |
| --- | --- |
| SUCCESS | 成功 |
| FAILURE | 失敗 |
| AUTH_001 | 缺少請求頭 validate-appkey |
| AUTH_002 | 缺少請求頭 validate-timestamp |
| AUTH_003 | 缺少請求頭 validate-recvwindow |
| AUTH_004 | 錯誤的請求頭 validate-recvwindow |
| AUTH_005 | 缺少請求頭 validate-algorithms |
| AUTH_006 | 錯誤的請求頭 validate-algorithms |
| AUTH_007 | 缺少請求頭 validate-signature |
| AUTH_101 | ApiKey不存在 |
| AUTH_102 | ApiKey未激活 |
| AUTH_103 | 簽名錯誤，參見[簽名常見錯誤](./signErrors.md) |
| AUTH_104 | 非綁定IP請求 |
| AUTH_105 | 報文過時 |
| AUTH_106 | 超出apikey權限 |
| SYMBOL_001 | 交易對不存在 |
| SYMBOL_002 | 交易對未開盤 |
| SYMBOL_003 | 交易對暫停交易 |
| SYMBOL_004 | 此交易對不支持您所在的國家 |
| SYMBOL_005 | 該市場不支持通過API進行交易 |
| SYMBOL_007 | 該交易對暫不支持改單 |
| SYMBOL_010 | 該市場不支持您進行交易 |
| SYMBOL_011 | 由於該交易幣對屬於高風險幣種，平臺暫時限制該交易對的交易，如需交易，請通過在線客服申請 |
| ORDER_001 | 平臺拒單 |
| ORDER_002 | 資金不足 |
| ORDER_003 | 交易對暫停交易 |
| ORDER_004 | 禁止交易 |
| ORDER_005 | 訂單不存在 |
| ORDER_006 | 過多的未完成訂單 |
| ORDER_007 | 子賬戶暫無交易權限 |
| ORDER_008 | 當前下單價格或數量精度異常 |
| ORDER_F0101 | 觸發價格過濾器-最小值 |
| ORDER_F0102 | 觸發價格過濾器-最大值 |
| ORDER_F0103 | 觸發價格過濾器-步進值 |
| ORDER_F0201 | 觸發數量過濾器-最小值 |
| ORDER_F0202 | 觸發數量過濾器-最大值 |
| ORDER_F0203 | 觸發數量過濾器-步進值 |
| ORDER_F0301 | 觸發金額過濾器-最小值 |
| ORDER_F0401 | 觸發開盤保護濾器或限價保護過濾器 |
| ORDER_F0501 | 觸發限價保護濾器-買單最大偏離度 |
| ORDER_F0502 | 觸發限價保護濾器-賣單最大偏離度 |
| ORDER_F0503 | 觸發限價保護濾器-買單限制係數 |
| ORDER_F0504 | 觸發限價保護濾器-賣單限制係數 |
| ORDER_F0601 | 觸發市價保護濾器 |
| COMMON_001  | 用戶不存在 |
| COMMON_002  | 系統繁忙，請稍後再試 |
| COMMON_003  | 操作失敗，請稍後再試 |
| CURRENCY_001  | 幣種信息異常 |
| DEPOSIT_001  | 充值暫未開放 |
| DEPOSIT_002  | 當前賬號安全等級較低，請綁定手機/郵箱/谷歌身份驗證器中的任意兩種安全驗證後再進行充值 |
| DEPOSIT_003  | 地址格式不正確，請重新輸入 |
| DEPOSIT_004  | 地址已存在，請重新輸入 |
| DEPOSIT_005  | 冷錢包地址未找到 |
| DEPOSIT_006  | 暫無充值地址，請稍後再試 |
| DEPOSIT_007  | 地址生成中，請稍後再試 |
| DEPOSIT_008  | 不支持充值 |
| WITHDRAW_001  | 提現暫未開放 |
| WITHDRAW_002  | 提幣地址不合法 |
| WITHDRAW_003  | 當前賬號安全等級較低，請綁定手機/郵箱/谷歌身份驗證器中的任意兩種安全驗證後再進行提現 |
| WITHDRAW_004  | 未添加提幣地址 |
| WITHDRAW_005  | 提幣地址不能爲空 |
| WITHDRAW_006  | Memo不能爲空 |
| WITHDRAW_008  | 觸發風控，暫不支持該幣提現 |
| WITHDRAW_009  | 提現失敗，本次提現中部分資產受T+1提幣限制 |
| WITHDRAW_010  | 提幣精度不合法 |
| WITHDRAW_011  | 可用餘額不足 |
| WITHDRAW_012  | 提現失敗，您今日剩餘提現額度不足 |
| WITHDRAW_013  | 提現失敗，您今日剩餘提現額度不足，可通過完成更高等級的實名認證提高額度 |
| WITHDRAW_014  | 該筆提現地址不能使用內部轉賬功能，請取消內部轉賬功能後再提交 |
| WITHDRAW_015  | 提現金額不足以抵扣手續費 |
| WITHDRAW_016  | 提幣地址已經存在 |
| WITHDRAW_017  | 本次提幣已處理，無法取消 |
| WITHDRAW_018  | Memo必須爲數字 |
| WITHDRAW_019  | Memo不正確，請重新輸入 |
| WITHDRAW_020  | 您今日提現額度已達上限，請明天再試 |
| WITHDRAW_021  | 您今日提現額度已達上限，本次最多隻能提現{0} |
| WITHDRAW_022  | 提現金額必須大於{0} |
| WITHDRAW_023  | 提現金額必須小於{0} |
| WITHDRAW_024  | 不支持提現 |
| WITHDRAW_025  | 請前往充值頁面創建FIO地址 |
| FUND_001  | 請求重複（一個bizId請求多次接口）  |
| FUND_002  | 餘額不足  |
| FUND_003  | 劃轉操作不支持  |
| FUND_004  | 解凍失敗  |
| FUND_005  | 劃轉禁止  |
| FUND_014  | 劃入賬戶id和劃出賬戶id不可以一樣  |
| FUND_015  | from和to 業務類型不可相同（用戶不可以操作自己現貨劃轉到現貨）  |
| FUND_017  | 參數錯誤  |
| FUND_018  | 凍結記錄無效  |
| FUND_019  | 解凍用戶不相等  |
| FUND_020  | 解凍幣種不相等  |
| FUND_021  | 操作不支持  |
| FUND_022  | 凍結記錄不存在  |
| FUND_044  | 金額最大長度爲113 不可超過限制  |
| SYMBOL_001  | 交易對不存在  |
| TRANSFER_001  | 請求重複（一個bizId請求多次接口）  |
| TRANSFER_002  | 餘額不足  |
| TRANSFER_003  | 用戶未註冊  |
| TRANSFER_004  | 幣種不允許劃轉  |
| TRANSFER_005  | 用戶幣種不允許劃轉  |
| TRANSFER_006  | 劃轉禁止  |
| TRANSFER_007  | 請求超時  |
| TRANSFER_012  | 幣種劃轉禁止  |
| GATEWAY_0001  | 觸發風控  |
| GATEWAY_0002  | 觸發風控  |
| GATEWAY_0003  | 觸發風控  |
| GATEWAY_0004  | 觸發風控  |
| GATEWAY_0005  | 觸發風控  |
