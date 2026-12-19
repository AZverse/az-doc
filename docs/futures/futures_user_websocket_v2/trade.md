---
title: "Transactions"
sidebar_position: 9
sidebar_label: "Transactions"
---

subscribe:
```js
  {
     "method": "SUBSCRIBE/UNSUBSCRIBE",
     "params": [
         "trade"
      ],
     "id": "{id}"
  }
```

**Response**

```json
{
    "ch": "trade",
    "data": {
            "id": "556931318219666113",
            "symbol": "btc_usdt",       // Symbol
            "orderSide": "BUY",         // Order side
            "positionSide": "LONG",     // Position side
            "orderId":"12312312",       // Order ID
            "price":"34244",            // Price
            "quantity":"0.5",           // Quantity (base coin)
            "isMaker": true,            // Is maker or not, true:maker;false:taker
            "marginUnfrozen":"123",     // Quantity of unfrozen margin
            "fee": "0.0002",            // Fee (string)
            "timestamp":1731231231000,  // Timestamp (ms)
            "clientOrderId":"123456"    // Client order ID
       },
    "ts": 1731231231000
}
```
