---
title: "獲取現貨+合約資產明細"
sidebar_position: 4
sidebar_label: "獲取現貨+合約資產明細"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/spot/balance/detail`</span>

現貨+合約資產明細聚合：彙總折算 + 現貨逐幣種明細 + 合約逐幣種明細。

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "summary": {
      "totalValue": "0",           //總資產折算USDT
      "spotBalance": "0",          //現貨餘額折算USDT
      "perpsBalance": "0",         //合約餘額折算USDT(含未實現盈虧)
      "perpsWalletBalance": "0",   //合約錢包餘額折算USDT
      "perpsBotBalance": "0",      //合約策略機器人餘額折算USDT
      "vaultBalance": "0",         //vault餘額折算USDT(含未實現盈虧)
      "predictBalance": "0",       //預測市場未結算持倉估值折算USDT
      "stockBalance": "0",        //股票資產折算USDT(已計入totalValue)
      "stockBalanceStatus": "LIVE", //股票估值狀態: LIVE=即時估值; STALE=本次估值失敗,沿用最近一次成功值; UNAVAILABLE=暫不可用,此時stockBalance為0且totalValue不含股票
      "unrealizedPnl": "0",        //合約未實現盈虧(USDT)
      "availableAmount": "0"       //可用餘額(USDT)
    },
    "spotDetails": [
      {
        "currency": "usdt",
        "currencyId": 0,
        "frozenAmount": "0",       //不可用(凍結+鎖倉+委託+提現)
        "freeze": "0",             //凍結
        "lock": "0",               //鎖倉
        "trade": "0",              //委託
        "withdraw": "0",           //提現
        "availableAmount": "0",    //可用數量
        "totalAmount": "0",        //總數量
        "convertBtcAmount": "0",   //折算BTC數量
        "convertUsdtAmount": "0",  //折算USDT數量
        "convertAvailableUsdtAmount": "0"  //折算USDT可用數量
      }
    ],
    "perpDetails": [
      {
        "accountId": 0,
        "userId": 0,
        "coin": "usdt",            //結算幣種
        "underlyingType": 1,       //合約類型(U本位/幣本位)
        "walletBalance": "0",      //錢包餘額
        "openOrderMarginFrozen": "0",  //掛單佔用保證金
        "isolatedMargin": "0",     //逐倉保證金
        "amount": "0",             //可用數量
        "totalAmount": "0",        //總數量
        "profit": "0",             //已實現盈虧
        "notProfit": "0"           //未實現盈虧
      }
    ]
  }
}
```
