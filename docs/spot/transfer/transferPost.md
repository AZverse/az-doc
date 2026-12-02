---
title: "Transfer between user business systems"
sidebar_position: 1
sidebar_label: "Transfer between user business systems"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/balance/transfer`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| bizId | `string` | true |  | Unique id for idempotent processing. Only letters, numbers, '-' and '_' are allowed (regex ^[A-Za-z0-9-_]+$) | Maximum length is 128 |
| from | `enum` | true |  | Fund transfer out account. from and to must not be equal (FUND_015), out-of-range value reports FUND_021 | SPOT / FUTURES_U |
| to | `enum` | true |  | Fund transfer in account. from and to must not be equal (FUND_015), out-of-range value reports FUND_021 | SPOT / FUTURES_U |
| currency | `string` | true |  | Currency name must be all lowercase (usdt,btc). Reports FUND_017 if the currency does not exist |  |
| amount | `bigDecimal` | true |  | Transfer amount. Must be a positive number; trailing zeros are stripped and precision is bounded by the currency maxPrecision (lower bound 10) |  |

**Response**

```json
{
  "rc": 0,
  "mc": "SUCCESS",
  "ma": [],
  "result": 123456 //The returned unique id of the transfer, it is recommended to store it for reconciliation
}
```
