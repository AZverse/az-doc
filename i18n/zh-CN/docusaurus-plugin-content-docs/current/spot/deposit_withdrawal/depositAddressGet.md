---
title: "获取充值地址"
sidebar_position: 2
sidebar_label: "获取充值地址"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/deposit/address`</span>

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| chain | `string` | true |  | 转账网络名称 |  |
| currency | `string` | true |  | 币种名称 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "address": "0xfa3abfa50eb2006f5be7831658b17aca240d8526",     //钱包地址
    "memo": "",
    "domainAddress": ""                                          //FIO 域名地址，仅 FIO 链返回，其它链为空
  }
}
```
