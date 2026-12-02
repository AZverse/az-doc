---
title: "Get the deposit address"
sidebar_position: 2
sidebar_label: "Get the deposit address"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/deposit/address`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| chain | `string` | true |  | network for deposit |  |
| currency | `string` | true |  | currency name |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "address": "0xfa3abfa50eb2006f5be7831658b17aca240d8526",     //wallet address
    "memo": "",
    "domainAddress": ""                                          //FIO domain address, only returned for the FIO chain; empty for other chains
  }
}
```
