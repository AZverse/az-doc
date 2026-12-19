---
title: "Cancell batch order"
sidebar_position: 7
sidebar_label: "Cancell batch order"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/spot/batch-order`</span>

Note: The parameters should be placed in the request body in the form of json

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| clientBatchId | `string` | false |  | client batch id |  |
| orderIds | `array` | true |  | 1-300 order ids, eg: 6216559590087220004, <br> 6216559590087220005 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {}
}
```
