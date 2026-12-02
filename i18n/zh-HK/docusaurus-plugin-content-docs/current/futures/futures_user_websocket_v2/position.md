---
title: "倉位變更"
sidebar_position: 8
sidebar_label: "倉位變更"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "position"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "position",
    "data": {
                "accountId": 8654006125462,    //賬號id
                "accountType": 0,              //賬號類型
                "symbol": "btc_usdt",          //交易對
                "contractType": "PERPETUAL",   //合約類型，PERPETUAL
                "positionType": "CROSSED",     //"ISOLATED", "CROSSED"
                "positionSide": "LONG",        //倉位方向
                "positionSize": "0.2",         //持倉數量（標的幣）
                "closeOrderSize": "0",         //平倉掛單數量（標的幣）
                "availableCloseSize": "0.2",   //可平數量（標的幣）
                "realizedProfit": "-113.4475", //已實現盈虧
                "entryPrice": "107577.0",      //開倉均價
                "openOrderSize": "0",          //開倉訂單佔用數量（標的幣）
                "isolatedMargin": "21.59097358", //逐倉保證金
                "openOrderMarginFrozen": "0.00000000", //開倉訂單佔用保證金
                "underlyingType": "U_BASED",    //COIN_BASED, U_BASED
                "leverage": 10,                //槓桿倍數
                "state": 1,                    //倉位狀態
                "closeProfit": "232.7172",     //平倉盈虧
                "totalFee": "-133.1456",       //手續費
                "totalFundFee": "-213.0191",   //資金費用
                "markPrice": "106208.1",       //標記價格
                "marginCoin": "usdt",          //保證金幣種
                "profitId": "556931318219666113",   //全倉止盈止損id（無則爲null）
                "triggerPriceType": "LATEST_PRICE", //全倉止盈止損觸發價格類型
                "triggerProfitPrice": "120000.0",   //全倉止盈觸發價
                "triggerStopPrice": "100000.0",     //全倉止損觸發價
                "profitFixedLatest": {              //最新的部分倉位止盈止損（無則爲空對象 {}）
                    "profitId": "556931318219666114",
                    "triggerPriceType": "LATEST_PRICE",
                    "triggerProfitPrice": "121000.0",
                    "triggerStopPrice": "99000.0"
                },
                "profitFixedCount": 2,         //部分倉位止盈止損總數
                "updatedTime": 1762184243057
       },
    "ts": 1762184243057
}
```
