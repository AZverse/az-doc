---
title: "Create track"
sidebar_position: 13
sidebar_label: "Create track"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/entrust/create-track`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| callback | `string` | true | N/A | Callback range configuration | FIXED;PROPORTION |
| callbackVal | `number` | true | N/A | Callback value | Greater than 0 |
| orderSide | `string` | true | N/A | Order side | BUY;SELL |
| origQty | `number` | true | N/A | Original quantity (base coin) |  |
| positionSide | `string` | false | N/A | Position side:LONG;SHORT. Required for hedge-mode accounts; may be omitted for one-way position mode accounts | LONG;SHORT |
| positionType | `string` | true | N/A | Position type | CROSSED;ISOLATED |
| symbol | `string` | true | N/A | Trading pair |  |
| triggerPriceType | `string` | true | N/A | Trigger price type:INDEX_PRICE(Index price)；MARK_PRICE(Mark price)；LATEST_PRICE(latest price) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| activationPrice | `number` | false | N/A | Activation price |  |
| clientMedia | `string` | false | N/A | Client media |  |
| clientMediaChannel | `string` | false | N/A | Client media channel |  |
| clientOrderId | `string` | false | N/A | client order id |  |
| expireTime | `integer` | false | N/A | expire time |  |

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
