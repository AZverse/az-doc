---
title: "Cancel the current pending order"
sidebar_position: 9
sidebar_label: "Cancel the current pending order"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/spot/open-order`</span>

#### **Limit Flow Rules**
10/s/apikey <br> Note: The parameters should be placed in the request body in the form of json

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | Trading pair, if not filled in, represents all |  |
| bizType | `string` | false |  | SPOT, PREDICTION |  |
| side | `string` | false |  | BUY,SELL |  |
| mode | `string` | false | CMD | cancel mode: CMD (bulk cancel by command), ITERATOR (cancel one by one) |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {}   //ITERATOR mode: result is true/false (whether any order was cancelled); CMD mode: no data
}
```
