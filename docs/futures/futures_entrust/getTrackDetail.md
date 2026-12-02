---
title: "Get single track detail"
sidebar_position: 15
sidebar_label: "Get single track detail"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/track-detail`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| trackId | `integer` | true | N/A | track id |  |

**Java**

```java
public void getTrackDetail() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/entrust/track-detail");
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
  },
  "returnCode": 0
}
```
