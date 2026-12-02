---
title: "提現詳情"
sidebar_position: 5
sidebar_label: "提現詳情"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/withdraw`</span>

#### **限流規則**

1/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| recordId | `string` | false |  | 提現記錄id，提現接口響應中獲取，建議優先使用 |  |
| clientOrderId | `string` | false |  | 客戶端ID |  |

**Response**

```json
{
    "rc": 0,
    "mc": "SUCCESS",
    "ma": [],
    "result": {      
        "id": 100,                     //提現記錄id，用於後期查詢提現歷史記錄
        "clientOrderId": "10",         //客戶端ID，字符串類型
        "type": "CHAIN_TRANSFER",      //提現類型，字符串枚舉名：CHAIN_TRANSFER-區塊鏈提現，INTERNAL_TRANSFER-內部提現，CMS_TRANSFER-管理後臺人工入賬
        "currency": "btc",             //幣種
        "chain": "Tron",               //網絡
        "address": "xxxxx",            //提現目標地址
        "memo": "yyyyy",               //memo
        "needSwap": false,             //是否需要 USDT/USDC 互換
        "fromAccount": "SPOT",         //資金來源賬戶，例如 SPOT、FUTURES
        "swapCurrency": null,          //互換後幣種（無互換時爲 null）
        "swapAmount": null,            //互換後數量，字符串類型（無互換時爲 null）
        "swapPrice": null,             //互換價格，字符串類型（無互換時爲 null）
        "status": "REVIEW",            //狀態，含義見公共模塊-充值/提現記錄狀態碼及含義
        "amount": "0.1",               //提現數量，字符串類型
        "fee": "0.0001",               //提現手續費，字符串類型
        "confirmations": 2,            //區塊確認數
        "transactionId": "490267492",  //交易hash
        "createdTime": 1737093343000   //提現時間
    }
}
```
