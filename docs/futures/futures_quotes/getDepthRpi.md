---
title: "Get RPI Depth Data of Trading Pairs"
sidebar_position: 10.5
sidebar_label: "Get RPI Depth Data of Trading Pairs"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/depth/rpi`</span>

> **RPI depth (includes RPI orders).** RPI orders are post-only orders that can only be filled by retail taker orders. The RPI view is the regular (non-RPI) order book **plus** the RPI orders that do not cross the best regular price on the opposite side: an RPI bid is shown only if its price is lower than the best regular ask, and an RPI ask only if its price is higher than the best regular bid (if there is no regular order on the opposite side, all RPI orders on this side are shown).
>
> Each level is `[price, total, nonRpi]`:
> * `nonRpi`: regular (non-RPI) quantity at this price; a value of 0 means the level only has RPI orders.
> * `total`: `nonRpi` + visible RPI quantity. The RPI quantity at this price is `total - nonRpi`.
>
> Levels whose `total` is 0 are not returned.
>
> For the regular book without RPI orders, see [Get Depth Data of Trading Pairs (Non-RPI)](./getDepth.md).

#### **Limit Flow Rules**
10/s/ip <br> Note：This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | Trading pair |  |
| level | `integer` | true | N/A | Level(min:1,max:1000) |  |

**Java**

```java
public void getRpiDepth() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/q/depth/rpi?symbol=btc_usdt&level=20");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": null,
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "t": 1761979495332,  //Timestamp
        "s": "btc_usdt",     //Trading pair
        "u": 1761965792147,  //updateId
        "b": [               //BID, each level [price, total, nonRpi]
            [
                "109923.4",  //price
                "5.2",       //total
                "0"          //nonRpi  (RPI only at this price: nonRpi = 0)
            ],
            [
                "109923.0",
                "18679",
                "18600"      //regular + RPI: RPI quantity = total - nonRpi
            ]
        ],
        "a": [               //ASK, each level [price, total, nonRpi]
            [
                "109923.5",
                "1773",
                "1773"       //regular only: total = nonRpi
            ]
        ]
  }
}
```
