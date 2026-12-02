---
title: "提現歷史"
sidebar_position: 6
sidebar_label: "提現歷史"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/withdraw/history`</span>

#### **時間範圍規則**

- `startTime` 和 `endTime` 必須成對傳入，只傳其中一個會報錯。
- 兩者都不傳時，默認查詢最近 3 個月。
- `startTime` 到 `endTime` 的跨度不能超過 6 個月。

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| currency | `string` | false |  | 幣種名稱，可從'獲取AZ可充提的幣種'接口中獲取 |  |
| chain | `string` | false |  | 轉賬網絡名稱，可從'獲取AZ可充提的幣種'接口中獲取 |  |
| status | `string` | false |  | 提現記錄的<a href="../documentation/publicModule#depositWithdrawStatusCn">狀態</a>，字符串類型（含義見公共模塊-充值/提現記錄狀態碼及含義） | SUBMIT、REVIEW、AUDITED、AUDITED_AGAIN、PENDING、SUCCESS、FAIL、CANCEL |
| fromId | `Long` | false |  | 上次開始分頁的Id，即記錄的主鍵id |  |
| direction | `String` | false | NEXT | 分頁方向 | NEXT：下一頁，PREV：上一頁 |
| limit | `int` | false | 10 | 每頁記錄數，最大不超過200 | 1<=limit<=200 |
| startTime | `Long` | false |  | 查詢範圍開始邊界，毫秒級時間戳。startTime 和 endTime 必須成對傳入。 |  |
| endTime | `Long` | false |  | 查詢範圍結束邊界，毫秒級時間戳。startTime 和 endTime 必須成對傳入。 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
        "hasPrev": true,                       //是否有上一頁
        "hasNext": true,                       //是否有下一頁
        "items": [
            {
                "id": 763111,                  //提現記錄id
                "clientOrderId": "10",         //客戶端ID，字符串類型
                "type": "CHAIN_TRANSFER",      //提現類型，字符串枚舉名：CHAIN_TRANSFER-區塊鏈提現，INTERNAL_TRANSFER-內部提現，CMS_TRANSFER-管理後臺人工入賬
                "currency": "usdt",            //幣種名稱
                "chain": "Ethereum",           //提現網絡
                "address": "0xfa3abfa50eb2",   //提現目標地址
                "memo": "",
                "needSwap": false,             //是否需要 USDT/USDC 互換
                "fromAccount": "SPOT",         //資金來源賬戶，例如 SPOT、FUTURES
                "swapCurrency": null,          //互換後幣種（無互換時爲 null）
                "swapAmount": null,            //互換後數量，字符串類型（無互換時爲 null）
                "swapPrice": null,             //互換價格，字符串類型（無互換時爲 null）
                "status": "REVIEW",            //狀態，含義見公共模塊-充值/提現記錄狀態碼及含義
                "amount": "30",                //提現金額，字符串類型
                "fee": "0",                    //提現手續費，字符串類型
                "confirmations": 0,            //區塊確認數
                "transactionId": "",           //交易哈希
                "createdTime": 1667763470000                                
            },
            {
                "id": 763107,
                "clientOrderId": "10", 
                "type": "CHAIN_TRANSFER",  
                "currency": "usdt",
                "chain": "Tron",
                "address": "TYnJJwaJKkqVvE2zEfUvFbHgKxVBY5zGq9",
                "memo": "",
                "needSwap": false,
                "fromAccount": "SPOT",
                "swapCurrency": null,
                "swapAmount": null,
                "swapPrice": null,
                "status": "REVIEW",
                "amount": "50",
                "fee": "1",
                "confirmations": 0,
                "transactionId": "",
                "createdTime": 1667428286000
            }
        ]
  }
}
```
