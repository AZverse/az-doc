---
title: "Create Reverse Trigger Orders"
sidebar_position: 20
sidebar_label: "Create Reverse Trigger Orders"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/entrust/create-reverse-plan`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | Trading pair |  |
| orderSide | `string` | true | N/A | Order side:BUY;SELL | BUY;SELL |
| origQty | `number` | true | N/A | Quantity (base coin) |  |
| price | `number` | false | N/A | Price |  |
| stopPrice | `number` | false | N/A | Trigger price |  |
| positionSide | `string` | false | N/A | Position side:LONG;SHORT. Required for hedge-mode accounts; may be omitted for one-way position mode accounts | LONG;SHORT |
| positionType | `string` | false | N/A | Position type:CROSSED(Cross margin);ISOLATED(Isolated margin) | CROSSED;ISOLATED |
| timeInForce | `string` | false | IOC | Valid way:GTC;IOC;FOK;GTX;GTX_SELF_CANCEL | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| triggerPriceType | `string` | true | N/A | Trigger price type:INDEX_PRICE(Index price)；MARK_PRICE(Mark price)；LATEST_PRICE(latest price) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| expireTime | `integer` | false | N/A | Expiration time |  |
| clientOrderId | `string` | false | N/A | Client order ID |  |
| clientMedia | `string` | false | N/A | Client media |  |
| clientMediaChannel | `string` | false | N/A | Client media channel |  |

**Response**

```json
{
    "error": {
    "code": "",
    "msg": ""
    },
    "msgInfo": "",
    "result": {},
    "returnCode": 0
}
```
