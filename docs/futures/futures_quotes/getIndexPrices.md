---
title: "Get Index Price for All Trading Pairs"
sidebar_position: 12
sidebar_label: "Get Index Price for All Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/q/index-price`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair; if provided, only that pair is returned (single-element array) |  |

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
        "s": "eth_usdt",   //Trading pair
        "p": "3857.579503",//Price
        "t": 1761980457446 //Timestamp
    }
  ]
}
```
