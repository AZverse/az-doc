---
title: "餘額變更"
sidebar_position: 7
sidebar_label: "餘額變更"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "balance"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "balance",
    "data": {
                "coin": "usdt",                        //幣種
                "underlyingType": 2,                   //1:幣本位，2:U本位
                "walletBalance": "9652.09217635",      //錢包餘額
                "openOrderMarginFrozen": "0.00000000", //逐倉訂單凍結保證金
                "isolatedMargin": "0",                 //逐倉保證金
                "crossedMargin": "0",                  //全倉保證金（恆爲0，見 virtualCrossMargin）
                "availableBalance": "9613.51195739",   //可用餘額
                "virtualCrossMargin": "38.58021896",   //虛擬全倉保證金（僅 usdt，其它幣種爲0）
                "virtualOpenOrderMarginFrozen": "0.00000000", //虛擬全倉訂單凍結保證金（僅 usdt，其它幣種爲0）
                "virtualCrossNotProfit": "0"           //虛擬全倉未實現盈虧
       },
    "ts": 1762184243057
}
```
