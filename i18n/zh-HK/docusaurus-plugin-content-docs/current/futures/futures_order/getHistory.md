---
title: "查詢歷史訂單"
sidebar_position: 1.1
sidebar_label: "查詢歷史訂單"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/list-history`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對 |  |
| direction | `string` | false | NEXT | 方向（PREV:上一頁；NEXT:下一頁） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 條數 |  |
| startTime | `integer` | false | N/A | 起始時間 |  |
| endTime | `integer` | false | N/A | 結束時間 |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getMarketConfig");
	System.out.println(text);
}
```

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
          "orderId": "554845056780618880", //訂單id
          "symbol": "btc_usdt",        //交易對
          "orderType": "LIMIT",        //訂單類型
          "orderSide": "BUY",          //買賣方向
          "positionSide": "LONG",      //持倉方向
          "positionType": "CROSSED",   //倉位類型
          "timeInForce": "GTC",        //有效類型
          "closePosition": false,      //是否條件全平倉
          "price": "26972.9",          //委託價格
          "origQty": "4",              //數量（幣）
          "executedQty": "0",          //已成交數量（幣）
          "marginFrozen": "0.539458",  //佔用保證金
          "sourceType": "DEFAULT",     //來源類型
          "forceClose": false,         //是否是強平訂單
          "leverage": 20,
          "state": "NEW",              //訂單狀態 NEW：新建訂單（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤銷；FILLED：全部成交；CANCELED：已撤銷；REJECTED：下單失敗；EXPIRED：已過期
          "createdTime": 1761987370059,//創建時間
          "updatedTime": 1761987370106,
          "markPrice": "110181.6",     //訂單上的標記價格
          "profit": false              //是否觸發止盈止損訂單
      }
    ]
  },
  "returnCode": 0
}
```
