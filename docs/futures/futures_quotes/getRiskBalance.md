---
title: "Get Trading Pair Risk Fund Balance"
sidebar_position: 20
sidebar_label: "Get Trading Pair Risk Fund Balance"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/contract/risk-balance`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | Trading pair |  |
| direction | `string` | false | NEXT | Direction（PREV:Previous page；NEXT:Next page） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | Limit |  |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/getKLine?market=btc_usdt&type=1min&since=0");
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
