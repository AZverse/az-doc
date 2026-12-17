---
title: "充值歷史"
sidebar_position: 3
sidebar_label: "充值歷史"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/deposit/history`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| currency | `string` | false |  | 幣種名稱，可從“獲取AZ可充提的幣種”接口中獲取 |  |
| chain | `string` | false |  | 轉賬網絡名稱，可從“獲取AZ可充提的幣種”接口中獲取 |  |
| status | `string` | false |  | 充值記錄的<a href="../documentation/publicModule#depositWithdrawStatusCn">狀態</a> | SUBMIT、REVIEW、AUDITED、AUDITED_AGAIN、PENDING、SUCCESS、FAIL、CANCEL |
| fromId | `long` | false |  | 上次開始分頁的Id，即記錄的主鍵id |  |
| direction | `string` | false | NEXT | 分頁方向 | NEXT：下一頁，PREV：上一頁 |
| limit | `int` | false | 10 | 每頁記錄數，最大不超過200 | 1<=limit<=200 |
| startTime | `long` | false |  | 查詢範圍開始邊界，毫秒級時間戳 |  |
| endTime | `long` | false |  | 查詢範圍結束邊界，毫秒級時間戳 |  |
| transactionId | `string` | false |  | 交易哈希，精確匹配；可與其他篩選條件同時使用 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,            //是否有上一頁
    "hasNext": true,            //是否有下一頁
    "items": [
      {
         "id": 169669597,       //提現記錄id
         "currency": "xlm2",    //幣種名稱
         "chain": "XLM",        //轉賬網絡名稱
         "memo": "441824256",   //memo
         "toAccount": "SPOT",   //入賬賬戶，例如 SPOT、FUTURES
         "swapCurrency": "usdt",//互換後幣種（僅當充值資產被自動互換時返回，否則爲 null）
         "swapAmount": "0.1",   //互換後數量，字符串類型（無互換時爲 null）
         "swapPrice": "1",      //互換價格，字符串類型（無互換時爲 null）
         "status": "SUCCESS",   //充值狀態
         "amount": "0.1",       //充值金額
         "confirmations": 12,   //區塊確認數
         "transactionId": "28dd15b5c119e00886517f129e5e1f8283f0286b277bcd3cd1f95f7fd4a1f7fc",   //交易哈希
         "address": "GBY6UIYEYLAAXRQXVO7X5I4BSSCS54EAHTUILXWMW6ONPM3PNEA3LWEC",     //充值目標地址
         "fromAddr": "GBTISB3JK65DG6LEEYYFW33RMMDHBQ65AEUPE5VDBTCLYYFS533FTG6Q",    //來源地址
         "createdTime": 1667260957000   //充值時間，毫秒級時間戳
      }
    ]
  }
}
```
