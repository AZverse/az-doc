---
title: "提現"
sidebar_position: 4
sidebar_label: "提現"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/withdraw`</span>

注意：參數以json形式放在body中

注意：支持兩種提現方式，`address` 與 `internalAddress` 必須且只能傳一個；同時傳或都不傳會返回 "Parameter Incorrect"。

- **鏈上提現**：傳 `address` 和 `chain`。
- **站內轉賬**：傳 `internalAddress`，轉給其他 AZ 用戶。`internalAddress` 可以是收款人的 AZ 錢包地址、收款人的 AZ 充值地址（任一網絡），或收款人的註冊郵箱（不區分大小寫）。無需傳 `chain` 和 `memo`，不收手續費。

注意：提現目的地（包括站內轉賬收款人）受該 API Key 的提現設定約束，如需配置請聯繫平台。
#### **限流規則**

1/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| fromAccount | `string` | false | SPOT | 提現賬戶類型，現貨或者是合約 | SPOT; FUTURES_U |
| currency | `string` | true |  | 幣種名稱，可從'獲取AZ可充提的幣種'接口中獲取 |  |
| chain | `string` | false |  | 轉賬網絡名稱，可從'獲取AZ可充提的幣種'接口中獲取。鏈上提現必填，站內轉賬無需傳。 |  |
| clientOrderId | `string` | false |  | 自定義客戶端ID，正則：^[a-zA-Z0-9_]{4,32}$ |  |
| amount | `number` | true |  | 提現金額，包含手續費部分 |  |
| address | `string` | false |  | 鏈上提現地址。`address` 與 `internalAddress` 二選一。 |  |
| internalAddress | `string` | false |  | 站內轉賬收款人：收款人的 AZ 錢包地址、AZ 充值地址或註冊郵箱。`address` 與 `internalAddress` 二選一。 |  |
| memo | `string` | false |  | memo，對於EOS類似的需要memo的鏈必傳。僅鏈上提現使用。 |  |
| toAccountId | `number` | false |  | 不支持，該參數會被忽略。站內轉賬請使用 `internalAddress`。 |  |

**Request（鏈上提現）**

```json
{
    "currency":"zb",
    "chain":"Ethereum",
    "amount":1000,
    "address":"0xfa3abfa50eb2006f5be7831658b17aca240d8526",
    "memo":""
}
```

**Request（站內轉賬）**

```json
{
    "currency":"usdt",
    "amount":100,
    "internalAddress":"user@example.com"
}
```

**Response**

```json
{
    "rc": 0,
    "mc": "SUCCESS",
    "ma": [],
    "result": {      
        "id": 100    //Long  提現記錄id，用於後期查詢提現歷史記錄。站內轉賬在提現歷史中 `type` 為 INTERNAL_TRANSFER
    }
}
```

#### **站內轉賬錯誤碼**

| 錯誤碼 | 說明 |
| --- | --- |
| WITHDRAW_042 | 收款人不是 AZ 平台賬戶 |
| WITHDRAW_043 | 不能轉給自己 |
| WITHDRAW_044 | 不能轉到自己的充值地址 |
| WITHDRAW_049 | 出於安全考慮，該 API Key 不支持向此地址提現 |
