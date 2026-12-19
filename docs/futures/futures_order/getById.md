---
title: "See Orders by ID"
sidebar_position: 4
sidebar_label: "See Orders by ID"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/trade/v1/order/detail`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | Order ID (pass either orderId or clientOrderId; orderId takes precedence if both are passed) |  |
| clientOrderId | `string` | false | N/A | Client order ID (pass either orderId or clientOrderId) |  |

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
      "orderId": "554854882113899648", //Order id
      "clientOrderId": "abc123",       //Client order ID
      "symbol": "btc_usdt",            //Trading pair
      "orderType": "LIMIT",            //Order type
      "orderSide": "BUY",              //Order side
      "positionSide": "LONG",          //Position side
      "positionType": "CROSSED",       //Position type
      "timeInForce": "GTC",            //Valid type
      "reduceOnly": false,             //Reduce-only order
      "positionMode": 0,               //Position mode when the order was placed: 0 hedge mode; 1 one-way mode
      "closePosition": false,          //Whether to close all when order condition is triggered
      "price": "26972.9",              //Order price
      "origQty": "4",                  //Quantity (base)
      "avgPrice": null,                //Average fill price
      "executedQty": "0",              //Volume (base)
      "marginFrozen": "0.539458",      //Occupied margin
      "sourceType": "DEFAULT",         //Source type
      "forceClose": false,             //Is it a liquidation order
      "leverage": 20,                  //Leverage
      "openPrice": null,               //Open price (calculated from the average close price)
      "closeProfit": "0",              //Realized PnL of closing
      "bonusDeduct": "0",              //Loss borne by the trial bonus when closing (excluding fee); 0 if none
      "voucherId": null,               //Trial voucher ID; null for ordinary orders
      "remark": null,                  //Remark
      "sourceId": null,                //Trigger ID of the conditional order
      "triggerPriceType": null,        //Trigger price type: INDEX_PRICE;MARK_PRICE;LATEST_PRICE
      "triggerProfitPrice": null,      //Take-profit trigger price
      "triggerStopPrice": null,        //Stop-loss trigger price
      "profitDelegateOrderType": null, //Take-profit delegate order type: LIMIT;MARKET
      "profitDelegateTimeInForce": null, //Take-profit delegate time in force
      "profitDelegatePrice": null,     //Take-profit delegate price
      "stopDelegateOrderType": null,   //Stop-loss delegate order type: LIMIT;MARKET
      "stopDelegateTimeInForce": null, //Stop-loss delegate time in force
      "stopDelegatePrice": null,       //Stop-loss delegate price
      "cancelReason": null,            //Cancel reason; empty if unknown (historical orders)
      "state": "NEW",                  //Order state:NEW：New order (unfilled);PARTIALLY_FILLED:Partial deal;PARTIALLY_CANCELED:Partial revocation;FILLED:Filled;CANCELED:Cancled;REJECTED:Order failed;EXPIRED：Expired
      "createdTime": 1761989712601,    //Create time
      "updatedTime": 1761989712656,    //Update time
      "markPrice": "110037.1",         //Mark Price
      "profit": false                  //Is Take-Profit/Stop-Loss Order Triggered
  }
}
```
