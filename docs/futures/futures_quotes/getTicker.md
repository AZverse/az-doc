---
title: "Get Market Information for Specific Trading Pair"
sidebar_position: 7
sidebar_label: "Get Market Information for Specific Trading Pair"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker`</span>

Note：This method does not require a signature.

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
        "s": "btc_usdt",        //Trading pair
        "o": "109658.1",        //The first transaction price 24 hours ago
        "c": "109981.3",        //Latest price
        "h": "114308.1",        //Highest price in 24 hours
        "l": "108600.0",        //Lowest price in 24 hours
        "v": "3128038",         //24h transaction quantity (base)
        "uv": "34412784.72516", //24h transaction amount (quote)
        "r": "0.0029",          //24h Price Fluctuation Limit
        "bp": "110044.9",       //bid price (buy one price)
        "bq": "9667",           //bid qty (buy one quantity)
        "ap": "110045.0",       //ask price (sell one price)
        "aq": "13619",          //ask qty (sell one quantity)
        "ix": "109980.5",       //index price
        "mx": "109981.0",       //mark price
        "ts": 1761978054921     //Timestamp
  }
}
```
