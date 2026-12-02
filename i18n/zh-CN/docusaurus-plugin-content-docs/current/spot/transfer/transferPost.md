---
title: "用户业务系统间划转"
sidebar_position: 1
sidebar_label: "用户业务系统间划转"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/spot/balance/transfer`</span>

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| bizId | `string` | true |  | 唯一id 用作重复请求幂等。仅允许字母、数字、'-' 和 '_'（正则 ^[A-Za-z0-9-_]+$） | 最大长度为128 |
| from | `enum` | true |  | 划出业务账户。from 与 to 不能相同（FUND_015），取值越界报 FUND_021 | SPOT / FUTURES_U |
| to | `enum` | true |  | 划入业务账户。from 与 to 不能相同（FUND_015），取值越界报 FUND_021 | SPOT / FUTURES_U |
| currency | `string` | true |  | 币种名称必须全部小写（usdt，btc）。币种不存在报 FUND_017 |  |
| amount | `bigDecimal` | true |  | 划转的数量。必须为正数；末尾零会被去除，精度受币种 maxPrecision 约束（下限 10） |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [],
  "result": 123456  //返回的划转唯一id 建议存储用来对账
}
```
