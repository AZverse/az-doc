---
title: "獲取充值地址"
sidebar_position: 2
sidebar_label: "獲取充值地址"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/deposit/address`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| chain | `string` | true |  | 轉賬網絡名稱 |  |
| currency | `string` | true |  | 幣種名稱 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "address": "0xfa3abfa50eb2006f5be7831658b17aca240d8526",     //錢包地址
    "memo": "",
    "domainAddress": ""                                          //FIO 域名地址，僅 FIO 鏈返回，其它鏈爲空
  }
}
```
