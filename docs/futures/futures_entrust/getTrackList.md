---
title: "Get track list(all active)"
sidebar_position: 16
sidebar_label: "Get track list(all active)"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/track-list`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| page | `integer` | false | 1 | page |  |
| size | `integer` | false | 10 | Quantity of a single page |  |
| endTime | `integer` | false | N/A |  |  |
| startTime | `integer` | false | N/A | start time |  |
| symbol | `string` | false | N/A | symbol |  |

**Java**

```java
public void getTrackDetail() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/entrust/track-list");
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
        "activationPrice": 0,      //Activation price
        "avgPrice": 0,             //Average price
        "callback": "",            //Callback range configuration 1:PROPORTION 2:FIXED
        "callbackVal": 0,          //Callback value
        "configActivation": false, //Whether to configure activation price
        "createdTime": 0,          //Creat time
        "currentPrice": 0,         //Real-time price, compared with the activation price and order price, to determine the direction of the activation price
        "desc": "",                //Describe
        "executedQty": 0,          //Actual transaction quantity
        "orderSide": "",           //Order side
        "ordinary": true,          //
        "origQty": 0,              //Quantity (base coin)
        "positionSide": "",        //Position side
        "price": 0,                //Order price
        "state": "",               //Order state: NOT_ACTIVATION:inactivated;NOT_TRIGGERED:not triggered;TRIGGERING:triggering;TRIGGERED:triggered;USER_REVOCATION:user revocation;PLATFORM_REVOCATION:platform rejects;EXPIRED:expired;DELEGATION_FAILED:delegation failed
        "stopPrice": 0,            //Trigger price
        "symbol": "",              //Symbol
        "trackId": 0,              //Track id
        "triggerPriceType": "",    //Trigger price type
        "updatedTime": 0           //Update time
      }
    ],
    "page": 1,                     //Page
    "ps": 10,                      //Page size
    "total": 20                    //Total
  },
  "returnCode": 0
}
```
