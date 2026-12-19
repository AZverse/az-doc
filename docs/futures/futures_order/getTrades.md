---
title: "See Transaction Details"
sidebar_position: 1.1
sidebar_label: "See Transaction Details"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/trade/v1/order/trade-list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | Order ID |  |
| symbol | `string` | false | N/A | Trading pair |  |
| startTime | `integer` | false | N/A | start time |  |
| endTime | `integer` | false | N/A | end time |  |
| fromId | `string` | false |  | Start ID, e.g. 6216559590087220004 |  |
| direction | `string` | false | NEXT | query direction | query direction:PREV, NEXT |
| size | `int` | false | 10 | Limit number, max 100 | 1<=limit<=100 |
| orderSide | `integer` | false | N/A | Order side: 1 BUY; 2 SELL | 1;2 |
| positionDirection | `string` | false | N/A | Open/close direction, multiple values separated by comma or repeated parameters | OPEN_LONG;CLOSE_LONG;OPEN_SHORT;CLOSE_SHORT |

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
        "hasPrev": false,
        "hasNext": false,
        "items": [
            {
                "id": "123",                     //Id
                "orderId": "551497070209712960", //Order Id
                "execId": "551497070368784451",  //Execution Id
                "symbol": "btc_usdt",            //Symbol
                "quantity": "4",                 //Volume (base)
                "price": "108460.5",             //Price
                "fee": "0.02603052",             //Fee
                "feeCoin": "usdt",               //Currency of fee
                "timestamp": 1761189147896,      //Timestamp
                "takerMaker": "TAKER",           
                "orderSide": "BUY",              //Order Size
                "positionSide": "LONG",          //Position Size
                "voucherId": null,               //Trial voucher ID; null for ordinary orders
                "positionMode": 0,               //Position mode when the order was placed: 0 hedge mode; 1 one-way mode
                "sourceType": "MATCHER",         //Trade source
                "realizedPnl": "0",              //Realized PnL
                "couponDeductFee": "0",          //Fee deducted by coupon
                "bonusDeductFee": "0",           //Fee deducted by trial bonus
                "bonusFeeDeduct": "0",           //Fee deducted by trial bonus (same value as bonusDeductFee)
                "bonusLossDeduct": "0",          //Loss deducted by trial bonus
                "equityBonusFeeDeduct": "0",     //Fee deducted by equity bonus
                "equityBonusLossDeduct": "0"     //Loss deducted by equity bonus
            }
        ]
  }
}
```
