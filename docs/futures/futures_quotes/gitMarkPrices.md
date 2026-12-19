---
title: "Get Mark Price for All Trading Pairs"
sidebar_position: 14
sidebar_label: "Get Mark Price for All Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/q/mark-price`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair |  |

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
        "s": "btc_usdt",   //Trading pair
        "p": "110099.3",   //Price
        "t": 1761981389615 //Timestamp
    }
  ]
}
```
