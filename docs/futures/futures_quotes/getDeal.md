---
title: "Get Latest Transaction Information of Trading Pairs"
sidebar_position: 9
sidebar_label: "Get Latest Transaction Information of Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/q/deal`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |
| num | `integer` | false | 50 | Quantity | min:1 |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "returnCode": 0,
  "result": [
    {
        "t": 1761978847393, //Timestamp
        "s": "btc_usdt",    //Trading pair
        "p": "110088.8",    //Price
        "a": "3",           //Volume
        "m": "BID"          //Order side: BID / ASK
    }
  ]
}
```
