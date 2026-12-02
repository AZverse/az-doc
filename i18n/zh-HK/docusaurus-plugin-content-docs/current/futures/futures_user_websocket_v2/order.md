---
title: "用戶訂單"
sidebar_position: 10
sidebar_label: "用戶訂單"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "order"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "order",
    "data": {
         "symbol":"btc_usdt",         // 交易對
         "orderId": "1234",           // 訂單id
         "clientOrderId": "123456",   // 自定義訂單id
         "origQty": "0.5",            // 下單數量（標的幣）
         "avgPrice": "107577.0",      // 成交均價
         "executedQty":"0.5",         // 已成交數量（標的幣）
         "positionSide": "LONG",      // LONG, SHORT
         "marginFrozen":"123",        // 佔用保證金
         "state": "FILLED",           // 訂單狀態 NEW:新建;未成交;PARTIALLY_FILLED:部分成交;PARTIALLY_CANCELED:部分撤銷;FILLED:全部成交;CANCELED:已撤銷;REJECTED:下單失敗;EXPIRED:已過期
         "sourceType":"DEFAULT",      // DEFAULT:普通訂單;ENTRUST:計劃委託;PROFIT:止盈止損
         "price": "107500.0",         // 下單價格
         "orderSide": "BUY",          // 買賣方向
         "timeInForce": "GTC",        // 有效方式
         "orderType": "MARKET",       // 訂單類型 LIMIT:限價, MARKET:市價
         "lastTradeId": "556931318219666113", // 最後一次成交id
         "sourceId": "556931318219000000",    // 來源id（計劃委託/止盈止損訂單id，適用時）
         "leverage":20,               // 槓桿倍數
         "positionType": "ISOLATED",  // 倉位類型：CROSSED（全倉）;ISOLATED（逐倉）
         "isProfit": true,            // 是否止盈止損單；以下字段僅在 true 時出現
         "triggerPriceType": "LATEST_PRICE",     // 觸發價格類型
         "profitDelegateOrderType": "MARKET",    // 止盈委託訂單類型
         "profitDelegateTimeInForce": "GTC",     // 止盈委託有效方式
         "stopDelegateOrderType": "MARKET",      // 止損委託訂單類型
         "stopDelegateTimeInForce": "GTC",       // 止損委託有效方式
         "triggerProfitPrice": "120000.0",       // 止盈觸發價
         "profitDelegatePrice": "120000.0",      // 止盈委託價
         "triggerStopPrice": "100000.0",         // 止損觸發價
         "stopDelegatePrice": "100000.0",        // 止損委託價
         "createdTime": 1731231231000,           // 下單時間(ms)
         "updatedTime": 1731231231000            // 更新時間(ms)
       },
    "ts": 1731231231000
}
```
