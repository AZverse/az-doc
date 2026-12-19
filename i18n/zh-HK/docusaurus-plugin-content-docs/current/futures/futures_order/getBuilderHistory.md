---
title: "查詢Builder歷史訂單"
sidebar_position: 10
sidebar_label: "查詢Builder歷史訂單"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/builder/order/list-history`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| address | `string` | false | N/A | 用戶錢包地址（不傳則查詢該 builder 下所有用戶） |  |
| direction | `string` | false | NEXT | 方向（PREV:上一頁；NEXT:下一頁） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 每頁數量 | 1-50 |
| startTime | `integer` | false | N/A | 起始時間 |  |
| endTime | `integer` | false | N/A | 結束時間 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "hasNext": false,                     //是否有下一頁
    "hasPrev": false,                     //是否有上一頁
    "items": [ 
      {
          "orderId": "588227439032729152",  //訂單id
          "address": "0x1234...abcd",               //用戶錢包地址
          "clientOrderId": "o_2017927366688374785",
          "symbol": "mathbb_usdt",          //交易對
          "orderSide": "SELL",              //買賣方向
          "orderType": "LIMIT",             //訂單類型
          "price": "2.0283",                //委託價格
          "origQty": "494",                 //數量（幣）
          "avgPrice": "2.0284",             //實際成交均價
          "executedQty": "494",             //已成交數量（幣）
          "marginFrozen": "0",              //佔用保證金
          "state": "FILLED",                //訂單狀態 NEW：新建訂單（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤銷；FILLED：全部成交；CANCELED：已撤銷；REJECTED：下單失敗；EXPIRED：已過期
          "positionSide": "SHORT",          //持倉方向
          "positionType": "CROSSED",        //倉位類型
          "timeInForce": "GTC",             //有效類型
          "closePosition": false,           //是否條件全平倉
          "forceClose": false,              //是否是強平訂單
          "leverage": 1,
          "openPrice": "2.0283",                    //開倉價格（根據平倉均價計算）
          "closeProfit": "0",                       //平倉盈虧
          "fee": "0.00230466",              //手續費
          "builderFee": "0.0006914",        //builder手續費
          "createdTime": 1769946350202,
          "updatedTime": 1769946350254
      }
    ]
  },
  "returnCode": 0
}
```
