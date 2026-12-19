---
title: "Create Orders"
sidebar_position: 1
sidebar_label: "Create Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/order/create`</span>

#### **OrigQty Calculation Formula**

###### **Formula**  

origQty = (Balance * Percent * Leverage ) / Mark_price

###### **Explain**

    Balance : (walletBalance - openOrderMarginFrozen) , api: /future/user/v1/compat/balance/list  

    Percent : user input , exp: 0.2 

    Leverage : leverage your want , exp: 20 

    Mark_price : current symobl mark price , exp: 88888 (btc_usdt) 

    baseCoinPrecision : decimal precision kept for origQty (base coin) , api: /future/market/v1/public/symbol/detail  

###### **Example**
10000 * 0.2 * 20 / 88888 = 0.45 (kept to baseCoinPrecision)

#### **Limit Flow Rules**
200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `string` | false | N/A | Client order ID |  |
| symbol | `string` | true |  | Trading pair |  |
| orderSide | `string` | true | N/A | Order side:BUY;SELL | BUY;SELL |
| orderType | `string` | true | N/A | Order type:LIMIT；MARKET | LIMIT；MARKET |
| origQty | `number` | true | N/A | Quantity (base) |  |
| price | `number` | false | N/A | Price |  |
| timeInForce | `string` | false | GTC | Valid way:GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL | GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL |
| triggerProfitPrice | `number` | false | N/A | Stop profit price |  |
| triggerStopPrice | `number` | false | N/A | Stop loss price |  |
| positionSide | `string` | false | N/A | Position side:LONG;SHORT (may be omitted for one-way position accounts) | LONG;SHORT |
| reduceOnly | `boolean` | false | false | Reduce-only order |  |
| stp | `boolean` | false | false | Self-trade prevention: true forbids self-trade; false allows it |  |
| marketOrderLevel | `integer` | false | N/A | Best-level for market orders: 1 = counterparty price; 5, 10, 15 = depth level |  |
| triggerPriceType | `string` | false | N/A | Trigger price type for take-profit/stop-loss | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| profitDelegateOrderType | `string` | false | N/A | Take-profit delegate order type | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | Take-profit delegate time in force | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | Take-profit delegate price |  |
| stopDelegateOrderType | `string` | false | N/A | Stop-loss delegate order type | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | Stop-loss delegate time in force | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | Stop-loss delegate price |  |
| leverage | `integer` | false | N/A | Leverage |  |
| marginCoin | `string` | false | Quote coin | Margin coin, e.g. USDT/USDC/USDS; defaults to the quote coin of the trading pair if not passed |  |
| newOrderRespType | `string` | false | ACK | Response type:ACK returns the order id once accepted;RESULT waits up to 1 second for MARKET and IOC/FOK LIMIT orders and returns the final order state (see below) | ACK;RESULT |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": "554845056780618880",  //Order Id
  "returnCode": 0
}
```

#### **newOrderRespType=RESULT**

- Omitted or `ACK`: unchanged, `result` is the order id string.
- `RESULT`: once accepted, `result` is an order object (see Response (RESULT)). MARKET orders and LIMIT orders with `timeInForce` `IOC` / `FOK` wait up to 1 second and return the final state; other orders (e.g. GTC) return immediately with `state` `NEW`.
- `state` `FILLED` / `CANCELED` / `REJECTED` is final: `executedQty` (filled quantity) / `avgPrice` (average fill price) / `cumQuote` (filled amount) are final values; `CANCELED` comes with `cancelReason`, e.g. `IOC_REMAINDER` (unfilled IOC remainder cancelled) or `FOK_NOT_FILLABLE` (FOK could not be fully filled).
- `state` `NEW`: the final state was not available within 1 second; use the WS order push or the order query API to get it.
- Differences from Binance: the unfilled part of IOC/FOK is `CANCELED` with `cancelReason` (Binance: `EXPIRED`); `FULL` is not supported.
- Any other value returns error code `invalid_params`; a rejected order returns the same response as without this parameter.
- When retrying with the same `clientOrderId`, keep the parameters identical: a duplicate returns the first order's current state (`duplicate: true`) without waiting again.

**Response (RESULT)**

```json
{
  "error": null,
  "msgInfo": "success",
  "result": {
    "orderId": "703665590157735680",
    "state": "FILLED",  //NEW;FILLED;CANCELED;REJECTED
    "symbol": "btc_usdt",
    "orderSide": "BUY",
    "positionSide": "LONG",
    "orderType": "MARKET",
    "origQty": "0.01",
    "executedQty": "0.01",
    "avgPrice": "44425.61",
    "cumQuote": "444.2561",  //cancelReason is added when CANCELED; empty fields are omitted
    "marginFrozen": "0",
    "ts": 1797468950334,
    "duplicate": false
  },
  "returnCode": 0
}
```
