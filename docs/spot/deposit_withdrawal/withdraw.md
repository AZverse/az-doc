---
title: "Withdraw"
sidebar_position: 4
sidebar_label: "Withdraw"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/withdraw`</span>

Note: The parameters are placed in the body in the form of json

Note: Two withdrawal types are supported. Provide exactly one of `address` and `internalAddress`; providing both or neither returns "Parameter Incorrect".

- **On-chain withdrawal**: pass `address` and `chain`.
- **Internal transfer**: pass `internalAddress` to transfer to another AZ user. `internalAddress` accepts the recipient's AZ wallet address, the recipient's AZ deposit address (any network), or the recipient's registered email (case-insensitive). `chain` and `memo` are not required. No handling fee is charged.

Note: Withdrawal destinations, including internal transfer recipients, are subject to the API key's withdrawal settings. Contact the platform to configure them.
#### **Limit Flow Rules**

1/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| fromAccount | `string` | false | SPOT | Withdrawal Account Type, Spot Account or Perpetual Account | SPOT; FUTURES_U |
| currency | `string` | true |  | Currency name, which can be obtained from the 'Get the supported currencies for deposit or withdrawal' interface |  |
| chain | `string` | false |  | The name of the transfer network, which can be obtained from the 'Get the supported currencies for deposit or withdrawal' interface. Required for on-chain withdrawal; not required for internal transfer. |  |
| clientOrderId | `string` | false |  | Custom Client ID, regular：^[a-zA-Z0-9_]{4,32}$ |  |
| amount | `number` | true |  | Withdrawal amount, including handling fee |  |
| address | `string` | false |  | On-chain withdrawal address. Provide either `address` or `internalAddress`. |  |
| internalAddress | `string` | false |  | Internal transfer recipient: the recipient's AZ wallet address, AZ deposit address, or registered email. Provide either `address` or `internalAddress`. |  |
| memo | `string` | false |  | memo，For EOS similar chains that require memo must be transferred. On-chain withdrawal only. |  |
| toAccountId | `number` | false |  | Not supported; this parameter is ignored. Use `internalAddress` for internal transfer. |  |

**Request (on-chain withdrawal)**

```json
{
    "currency":"zb",
    "chain":"Ethereum",
    "amount":1000,
    "address":"0xfa3abfa50eb2006f5be7831658b17aca240d8526",
    "memo":""
}
```

**Request (internal transfer)**

```json
{
    "currency":"usdt",
    "amount":100,
    "internalAddress":"user@example.com"
}
```

**Response**

```json
{
    "rc": 0,
    "mc": "SUCCESS",
    "ma": [],
    "result": {      
        "id": 100    //Long  Withdrawal record id, used for querying withdrawal history later. Internal transfers appear in withdrawal history with `type` INTERNAL_TRANSFER.
    }
}
```

#### **Internal transfer error codes**

| Code | Description |
| --- | --- |
| WITHDRAW_042 | The recipient is not an AZ platform account |
| WITHDRAW_043 | Cannot transfer to yourself |
| WITHDRAW_044 | Cannot transfer to your own deposit address |
| WITHDRAW_049 | For security reasons, this API key does not support withdrawals to this address |
