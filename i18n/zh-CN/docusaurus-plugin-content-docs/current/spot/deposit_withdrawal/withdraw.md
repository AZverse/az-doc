---
title: "提现"
sidebar_position: 4
sidebar_label: "提现"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/withdraw`</span>

注意：参数以json形式放在body中

注意：支持两种提现方式，`address` 与 `internalAddress` 必须且只能传一个；同时传或都不传会返回 "Parameter Incorrect"。

- **链上提现**：传 `address` 和 `chain`。
- **站内转账**：传 `internalAddress`，转给其他 AZ 用户。`internalAddress` 可以是收款人的 AZ 钱包地址、收款人的 AZ 充值地址（任一网络），或收款人的注册邮箱（不区分大小写）。无需传 `chain` 和 `memo`，不收手续费。

注意：提现目的地（包括站内转账收款人）受该 API Key 的提现设置约束，如需配置请联系平台。
#### **限流规则**

1/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| fromAccount | `string` | false | SPOT | 提现账户类型，现货或者是合约 | SPOT; FUTURES_U |
| currency | `string` | true |  | 币种名称，可从'获取AZ可充提的币种'接口中获取 |  |
| chain | `string` | false |  | 转账网络名称，可从'获取AZ可充提的币种'接口中获取。链上提现必填，站内转账无需传。 |  |
| clientOrderId | `string` | false |  | 自定义客户端ID，正则：^[a-zA-Z0-9_]{4,32}$ |  |
| amount | `number` | true |  | 提现金额，包含手续费部分 |  |
| address | `string` | false |  | 链上提现地址。`address` 与 `internalAddress` 二选一。 |  |
| internalAddress | `string` | false |  | 站内转账收款人：收款人的 AZ 钱包地址、AZ 充值地址或注册邮箱。`address` 与 `internalAddress` 二选一。 |  |
| memo | `string` | false |  | memo，对于EOS类似的需要memo的链必传。仅链上提现使用。 |  |
| toAccountId | `number` | false |  | 不支持，该参数会被忽略。站内转账请使用 `internalAddress`。 |  |

**Request（链上提现）**

```json
{
    "currency":"zb",
    "chain":"Ethereum",
    "amount":1000,
    "address":"0xfa3abfa50eb2006f5be7831658b17aca240d8526",
    "memo":""
}
```

**Request（站内转账）**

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
        "id": 100    //Long  提现记录id，用于后期查询提现历史记录。站内转账在提现历史中 `type` 为 INTERNAL_TRANSFER
    }
}
```

#### **站内转账错误码**

| 错误码 | 说明 |
| --- | --- |
| WITHDRAW_042 | 收款人不是 AZ 平台账户 |
| WITHDRAW_043 | 不能转给自己 |
| WITHDRAW_044 | 不能转到自己的充值地址 |
| WITHDRAW_049 | 出于安全考虑，该 API Key 不支持向此地址提现 |
