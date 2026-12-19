---
title: "查詢所有交易對槓桿分層"
sidebar_position: 6
sidebar_label: "查詢所有交易對槓桿分層"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/leverage/bracket/list`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbols | `string` | false | N/A | 交易對，多個用逗號分隔（自動去除空格、忽略空項）；不傳則返回全部 |  |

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
      "symbol": "eth_usdt",
      "leverageBrackets": [
        {
            "symbol": "eth_usdt",       //交易對
            "bracket": 1,               //檔位
            "maxNominalValue": "50000", //該層最大名義價值
            "maintMarginRate": "0.004", //維持保證金率
            "startMarginRate": "0.005", //起始保證金率
            "maxStartMarginRate": "0.05", //最大起始保證金率
            "maxLeverage": "125",       //最大槓桿倍數
            "minLeverage": "1"          //最小槓桿倍數
        }
      ]
    }
  ]
}
```
