---
title: "根據id查詢訂單"
sidebar_position: 4
sidebar_label: "根據id查詢訂單"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/trade/v1/order/detail`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | 訂單id（orderId 與 clientOrderId 傳其一；同時傳入時以 orderId 為準） |  |
| clientOrderId | `string` | false | N/A | 自定義訂單id（orderId 與 clientOrderId 傳其一） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
      "orderId": "554854882113899648", //訂單id
      "clientOrderId": "abc123",       //自定義訂單id
      "symbol": "btc_usdt",            //交易對
      "orderType": "LIMIT",            //訂單類型
      "orderSide": "BUY",              //買賣方向
      "positionSide": "LONG",          //持倉方向
      "positionType": "CROSSED",       //倉位類型
      "timeInForce": "GTC",            //有效類型
      "reduceOnly": false,             //只減倉
      "positionMode": 0,               //下單時的持倉模式：0 雙向；1 單向
      "closePosition": false,          //是否條件全平倉
      "price": "26972.9",              //委託價格
      "origQty": "4",                  //數量（幣）
      "avgPrice": null,                //成交均價
      "executedQty": "0",              //已成交數量（幣）
      "marginFrozen": "0.539458",      //佔用保證金
      "sourceType": "DEFAULT",         //來源類型
      "forceClose": false,             //是否是強平訂單
      "leverage": 20,                  //下單時槓槓
      "openPrice": null,               //開倉價格（根據平倉均價計算）
      "closeProfit": "0",              //平倉盈虧
      "bonusDeduct": "0",              //平倉虧損中由體驗金承擔的合計（不含手續費）；無抵扣為 0
      "voucherId": null,               //體驗券ID；普通訂單為 null
      "remark": null,                  //備註
      "sourceId": null,                //條件觸發id
      "triggerPriceType": null,        //觸發價格類型：INDEX_PRICE;MARK_PRICE;LATEST_PRICE
      "triggerProfitPrice": null,      //止盈觸發價
      "triggerStopPrice": null,        //止損觸發價
      "profitDelegateOrderType": null, //止盈委託訂單類型：LIMIT;MARKET
      "profitDelegateTimeInForce": null, //止盈委託有效方式
      "profitDelegatePrice": null,     //止盈委託價格
      "stopDelegateOrderType": null,   //止損委託訂單類型：LIMIT;MARKET
      "stopDelegateTimeInForce": null, //止損委託有效方式
      "stopDelegatePrice": null,       //止損委託價格
      "cancelReason": null,            //撤單原因；空表示未知（歷史訂單）
      "state": "NEW",                  //訂單狀態 NEW：新建訂單（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤銷；FILLED：全部成交；CANCELED：已撤銷；REJECTED：下單失敗；EXPIRED：已過期
      "createdTime": 1761989712601,    //創建時間
      "updatedTime": 1761989712656,    //更新時間
      "markPrice": "110037.1",         //訂單上的標記價格
      "profit": false                  //是否觸發止盈止損訂單
  }
}
```
