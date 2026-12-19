---
title: "獲取所有交易對的標記價格"
sidebar_position: 14
sidebar_label: "獲取所有交易對的標記價格"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/q/mark-price`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "returnCode": 0,
  "result": [
    {
        "s": "btc_usdt",   //交易對
        "p": "110099.3",   //價格
        "t": 1761981389615 //時間戳
    }
  ]
}
```
