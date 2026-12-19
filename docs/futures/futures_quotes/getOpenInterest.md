---
title: "Get the open position of a trading pair"
sidebar_position: 21
sidebar_label: "Get the open position of a trading pair"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/contract/open-interest`</span>

#### **Limit Flow Rules**
1/s/ip <br> Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |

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
        "symbol": "btc_usdt",               //Trading pair
        "openInterest": "222.6832",         //Open position
        "openInterestUsd": "24442143.06946",//Open value
        "time": 1761985665202               //Timestamp
  }
}
```
