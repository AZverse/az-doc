---
title: "追蹤委託"
sidebar_position: 14
sidebar_label: "追蹤委託"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "track_entrust"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "track_entrust",
    "data": {
            "trackId": "556931318219666113",     // 追蹤委託id
            "symbol": "btc_usdt",                // 交易對
            "orderSide": "BUY",                  // 買賣方向 BUY, SELL
            "positionSide": "LONG",              // LONG, SHORT
            "configActivation": true,            // 是否配置了激活價
            "activationPrice": "108000.0",       // 激活價
            "currentPrice": "107800.0",          // 當前價
            "origQty": "0.5",                    // 下單數量（標的幣）
            "stopPrice": "107000.0",             // 觸發價
            "triggerPriceType": "LATEST_PRICE",  // 觸發價格類型
            "callback": "RATE",                  // 回調類型
            "callbackVal": "0.01",               // 回調值
            "state": "NOT_TRIGGERED",            // 狀態
            "desc": "",                          // 描述
            "createdTime": 1731231231000,        // 創建時間(ms)
            "updatedTime": 1731231231000         // 更新時間(ms)
       },
    "ts": 1731231231000
}
```
