---
title: "根據id查詢訂單"
sidebar_position: 4
sidebar_label: "根據id查詢訂單"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/detail`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | true | N/A | 訂單id |  |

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
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
      "orderId": "554854882113899648", //訂單id
      "symbol": "btc_usdt",            //交易對
      "orderType": "LIMIT",            //訂單類型
      "orderSide": "BUY",              //買賣方向
      "positionSide": "LONG",          //持倉方向
      "positionType": "CROSSED",       //倉位類型
      "timeInForce": "GTC",            //有效類型
      "closePosition": false,          //是否條件全平倉
      "price": "26972.9",              //委託價格
      "origQty": "4",                  //數量（幣）
      "executedQty": "0",              //已成交數量（幣）
      "marginFrozen": "0.539458",      //佔用保證金
      "sourceType": "DEFAULT",         //來源類型
      "forceClose": false,             //是否是強平訂單
      "leverage": 20,                  //下單時槓槓
      "state": "NEW",                  //訂單狀態 NEW：新建訂單（未成交）；PARTIALLY_FILLED：部分成交；PARTIALLY_CANCELED：部分撤銷；FILLED：全部成交；CANCELED：已撤銷；REJECTED：下單失敗；EXPIRED：已過期
      "createdTime": 1761989712601,    //創建時間
      "updatedTime": 1761989712656,    //更新時間
      "markPrice": "110037.1",         //訂單上的標記價格
      "profit": false                  //是否觸發止盈止損訂單
  }
}
```
