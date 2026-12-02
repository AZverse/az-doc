---
title: "See Trigger Orders"
sidebar_position: 4
sidebar_label: "See Trigger Orders"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/plan-list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pairs (queries all trading pairs if not passed) |  |
| page | `integer` | false | 1 | Page |  |
| size | `integer` | false | 10 | Quantity of a single page |  |
| startTime | `integer` | false | N/A | Start time |  |
| endTime | `integer` | false | N/A | End time |  |
| state | `string` | true | N/A | Order status NOT_TRIGGERED：New order (not triggered);TRIGGERING:Triggering;TRIGGERED:Triggered;USER_REVOCATION:User revocation;PLATFORM_REVOCATION:Platform revocation (rejection);EXPIRED:expired;UNFINISHED:Unfinished;HISTORY:(History) | NOT_TRIGGERED;TRIGGERING;TRIGGERED;USER_REVOCATION;PLATFORM_REVOCATION;EXPIRED;UNFINISHED;HISTORY |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getMarketConfig");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "items": [
      {
        "clientOrderId": "", //Client order ID
        "closePosition": false, //Whether triggered to close all
        "createdTime": 0, //Create time
        "entrustId": 0, //Order ID
        "entrustType": "", //Order type
        "marketOrderLevel": 0, //Best market price
        "orderSide": "", //Order side
        "ordinary": true,
        "origQty": 0, //Quantity (base coin)
        "positionSide": "", //Position side
        "price": 0, //Order price
        "state": "", //Order state:NOT_TRIGGERED：New order (not triggered);TRIGGERING:Triggering;TRIGGERED:Triggered;USER_REVOCATION:User revocation;PLATFORM_REVOCATION:Platform revocation (rejection);EXPIRED:expired;UNFINISHED:Unfinished;HISTORY:(History)
        "stopPrice": 0, //Trigger price
        "symbol": "", //Trading pair
        "timeInForce": "", //Valid way
        "triggerPriceType": "", //Trigger price type
        "updatedTime": 0, //Update time
        "executedQty": 0, //Actual filled quantity (base coin)
        "avgPrice": 0, //Actual filled avg price
        "delegateTriggerPriceType": "", //TP/SL trigger price type
        "triggerProfitPrice": 0, //TP trigger price
        "triggerStopPrice": 0, //SL trigger price
        "profitDelegateOrderType": "", //TP delegate order type
        "profitDelegateTimeInForce": "", //TP delegate time in force
        "profitDelegatePrice": 0, //TP delegate price
        "stopDelegateOrderType": "", //SL delegate order type
        "stopDelegateTimeInForce": "", //SL delegate time in force
        "stopDelegatePrice": 0, //SL delegate price
        "reverseOpenExecutedQty": 0, //Reverse open filled quantity (base coin)
        "reverseOpenAvgPrice": 0, //Reverse open filled avg price
        "reverseOrderId": 0, //Reverse order ID
        "reverseOpenOrderId": 0 //Reverse open order ID
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
