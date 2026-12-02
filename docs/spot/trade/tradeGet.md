---
title: "Query trade"
sidebar_position: 1
sidebar_label: "Query trade"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/trade`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | Trading pair, if not filled in, represents all |  |
| bizType | `string` | false |  | SPOT, PREDICTION |  |
| orderSide | `string` | false |  | BUY,SELL |  |
| orderType | `string` | false |  | LIMIT, MARKET |  |
| orderId | `number` | false |  |  |  |
| fromId | `number` | false |  | start id |  |
| direction | `string` | false |  | query direction:PREV, NEXT |  |
| limit | `number` | false | 20 | Limit number, max 100 |  |
| startTime | `number` | false |  | start time eg:1657682804112 |  |
| endTime | `number` | false |  |  |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,
    "hasNext": true,
    "items": [
      {
        "symbol": "BTC_USDT",  
        "tradeId": "6316559590087222001",  
        "orderId": "6216559590087220004",  
        "orderSide": "BUY",    
        "orderType": "LIMIT",  
        "bizType": "SPOT",    
        "time": 1655958915583,  
        "price": "40000",     
        "quantity": "1.2",    
        "quoteQty": "48000",   //amount
        "baseCurrency": "BTC",  
        "quoteCurrency": "USDT",  
        "fee": "0.5",   
        "feeCurrency": "USDT", 
        "takerMaker": "taker",         //takerMaker
        "symbolType": "normal",        //symbol type
        "rfq": false,                  //whether it is an RFQ trade
        "deductType": "COUPON",        //fee deduction type: COUPON, PLATFORM_CURRENCY, null
        "deductFee": "0.1",            //deducted fee
        "couponAmount": "0.1",         //coupon amount used
        "couponCurrency": "USDT"       //coupon currency
      }
    ]
  }
}
```
