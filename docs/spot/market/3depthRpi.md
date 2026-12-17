---
title: "Get RPI depth data"
sidebar_position: 4.5
sidebar_label: "Get RPI depth data"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/depth/rpi`</span>

> **RPI depth (includes RPI orders).** RPI orders are post-only orders that can only be filled by retail taker orders. The RPI view is the regular (non-RPI) order book **plus** the RPI orders that do not cross the best regular price on the opposite side: an RPI bid is shown only if its price is lower than the best regular ask, and an RPI ask only if its price is higher than the best regular bid (if there is no regular order on the opposite side, all RPI orders on this side are shown).
>
> Each level is `[price, total, nonRpi]`:
> * `nonRpi`: regular (non-RPI) quantity at this price; a value of 0 means the level only has RPI orders.
> * `total`: `nonRpi` + visible RPI quantity. The RPI quantity at this price is `total - nonRpi`.
>
> Levels whose `total` is 0 are not returned.
>
> For the regular book without RPI orders, see [Get depth data (Non-RPI)](./3depth.md).

#### **Limit Flow Rules**
10/s/ip <br> Note: This method does not require a signature.

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | trading pair  eg:btc_usdt |  |
| limit | `number` | false | 50 | effective minimum is 100: values below 100, including the default 50, are raised to 100 | 1~1000 |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": {
    "symbol": "btc_usdt",
    "timestamp": 1662445330524,
    "lastUpdateId": 1662445330525,     //Last updated record
    "bids": [                               //bids, each level [price, total, nonRpi]
      [
        "200.5000",                         //price
        "1.200000",                         //total
        "0.000000"                          //nonRpi  (RPI only at this price: nonRpi is 0)
      ],
      [
        "200.0000",
        "1.996000",
        "0.996000"                          //regular + RPI: RPI quantity = total - nonRpi
      ],
      [
        "100.0000",
        "0.001000",
        "0.001000"                          //regular only: total = nonRpi
      ]
    ],
    "asks": []                              //asks, each level [price, total, nonRpi]
  }
}
```
