---
title: "獲取單個幣種資產"
sidebar_position: 2
sidebar_label: "獲取單個幣種資產"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/balance`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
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
    "currency": "usdt",        //幣種
    "currencyId": 0,           //幣種ID
    "frozenAmount": "0",       //不可用(凍結+鎖倉+委託+提現)
    "freeze": "0",             //凍結
    "lock": "0",               //鎖倉
    "trade": "0",              //委託
    "withdraw": "0",           //提現
    "availableAmount": "0",    //可用數量
    "totalAmount": "0",        //總數量
    "convertBtcAmount": "0",   //折算BTC數量
    "convertUsdtAmount": "0",  //折算USDT數量
    "convertAvailableUsdtAmount": "0"  //折算USDT可用數量
  }
}
```
