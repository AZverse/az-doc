---
title: "Get Funding Rate Records"
sidebar_position: 19
sidebar_label: "Get Funding Rate Records"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/funding-rate-record`</span>

Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pair |  |
| id | `integer` | false | N/A | id |  |
| direction | `string` | false | NEXT | Direction（PREV:Previous page；NEXT:Next page） | PREV;NEXT |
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
        "hasPrev": false,                        //Is there a previous page
        "hasNext": true,                         //Is there a next page
        "items": [
            {
                "id": "554830922718404672",      //id
                "symbol": "btc_usdt",            //Trading pair
                "fundingRate": "-0.000162821857",//Latest funding rate
                "createdTime": 1761984000000,    //Create Timestamp
                "collectionInternal": 3600       //Billing Cycle (second)
            }
        ]
  }
}
```
