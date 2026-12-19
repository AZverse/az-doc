---
title: "獲取持倉信息"
sidebar_position: 7
sidebar_label: "獲取持倉信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/position/list`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對（不傳時查詢所有交易對的持倉信息） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
      "autoMargin": false, //是否自動追加保證金
      "availableCloseSize": "0", //可平倉數量（基礎幣）
      "closeOrderSize": "0", //平倉掛單數量（基礎幣）
      "entryPrice": "0", //開倉均價
      "isolatedMargin": "0", //逐倉保證金
      "leverage": 0, //槓桿倍數
      "openOrderMarginFrozen": "0", //開倉訂單保證金佔用
      "positionSide": "", //持倉方向
      "positionSize": "0", //持倉數量（基礎幣）
      "positionType": "", //倉位類型
      "realizedProfit": "0", //已實現盈虧
      "contractType": "", //合約類型：PERPETUAL（永續合約），PREDICT（預測合約）
      "markPrice": "0", //標記價格
      "closeProfit": "0", //平倉盈虧
      "updatedTime": "0", //更新時間
      "symbol": "" //交易對
    }
  ],
  "returnCode": 0
}
```
