---
title: "成交查詢"
sidebar_position: 1
sidebar_label: "成交查詢"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/trade`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易對，不傳代表所有 |  |
| bizType | `string` | false |  | 業務類型  SPOT-現貨, PREDICTION-預測市場 |  |
| orderSide | `string` | false |  | BUY-買,SELL-賣 |  |
| orderType | `string` | false |  | 訂單類型   LIMIT-限價, MARKET-市價 |  |
| orderId | `number` | false |  | 訂單號 |  |
| fromId | `number` | false |  | 分頁起始ID |  |
| direction | `string` | false |  | 查詢方向:PREV, NEXT |  |
| limit | `number` | false | 20 | 限制數量,最大100 |  |
| startTime | `number` | false |  | 開始時間 eg:1657682804112 |  |
| endTime | `number` | false |  | 結束時間 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,
    "hasNext": true,
    "items": [
      {
        "symbol": "BTC_USDT",               //交易對
        "tradeId": "6316559590087222001",   //成交單號
        "orderId": "6216559590087220004",   //訂單號
        "orderSide": "BUY",                 //訂單方向
        "orderType": "LIMIT",               //訂單類型
        "bizType": "SPOT",                  //業務類型
        "time": 1655958915583,              //成交時間
        "price": "40000",                   //成交價格
        "quantity": "1.2",                  //成交數量
        "quoteQty": "48000",                //成交金額
        "baseCurrency": "BTC",              //標的幣種類型
        "quoteCurrency": "USDT",            //報價幣種類型
        "fee": "0.5",                       //手續費資產金額
        "feeCurrency": "USDT",              //手續費資產類型
        "takerMaker": "taker",              //takerMaker
        "symbolType": "normal",             //交易對類型
        "rfq": false,                       //是否RFQ成交
        "deductType": "COUPON",             //手續費抵扣類型：COUPON-抵扣券, PLATFORM_CURRENCY-平臺幣, null-無
        "deductFee": "0.1",                 //抵扣的手續費
        "couponAmount": "0.1",              //抵扣券使用額度
        "couponCurrency": "USDT"            //抵扣券幣種
      }
    ]
  }
}
```
