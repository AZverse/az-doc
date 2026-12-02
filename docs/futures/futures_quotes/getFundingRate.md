---
title: "Get Funding Rate Information"
sidebar_position: 18
sidebar_label: "Get Funding Rate Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/funding-rate`</span>

#### **Limit Flow Rules**
1/s/ip <br> Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |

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
        "symbol": "btc_usdt",               //Trading Pair
        "fundingRate": -1.53695081E-4,      //Latest Funding Rate
        "nextCollectionTime": 1761984000000,//Next Billing Date
        "collectionInternal": 1             //Billing Cycle (hour)
  }
}
```
