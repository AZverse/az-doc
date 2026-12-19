---
title: "獲取所有交易對的指數價格"
sidebar_position: 12
sidebar_label: "獲取所有交易對的指數價格"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/q/index-price`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對；傳入時僅返回該交易對（單元素數組） |  |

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
        "s": "eth_usdt",   //交易對
        "p": "3857.579503",//價格
        "t": 1761980457446 //時間
    }
  ]
}
```
