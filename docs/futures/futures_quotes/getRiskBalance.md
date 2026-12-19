---
title: "Get Trading Pair Risk Fund Balance"
sidebar_position: 20
sidebar_label: "Get Trading Pair Risk Fund Balance"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/contract/risk-balance`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | Trading pair |  |
| direction | `string` | false | NEXT | Direction（PREV:Previous page；NEXT:Next page） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | Limit (when `limit=1`, the current balance is returned and `id` is empty) |  |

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
        "hasPrev": false,                     //Is there a previous page
        "hasNext": true,                      //Is there a next page
        "items": [
            {
                "id": "554744372432733187",   //id
                "coin": "usdt",               //Currency
                "amount": "-10624.3177",      //Balance
                "createdTime": 1761963365040  //Timestamp
            }
        ]
  }
}
```
