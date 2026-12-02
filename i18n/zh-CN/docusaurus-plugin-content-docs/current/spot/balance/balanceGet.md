---
title: "获取单个币种资产"
sidebar_position: 2
sidebar_label: "获取单个币种资产"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/balance`</span>

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| currency | `string` | true |  | eg:usdt |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "currency": "usdt",        //币种
    "currencyId": 0,           //币种ID
    "frozenAmount": "0",       //不可用(冻结+锁仓+委托+提现)
    "freeze": "0",             //冻结
    "lock": "0",               //锁仓
    "trade": "0",              //委托
    "withdraw": "0",           //提现
    "availableAmount": "0",    //可用数量
    "totalAmount": "0",        //总数量
    "convertBtcAmount": "0",   //折算BTC数量
    "convertUsdtAmount": "0",  //折算USDT数量
    "convertAvailableUsdtAmount": "0"  //折算USDT可用数量
  }
}
```
