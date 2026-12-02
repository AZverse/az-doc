---
title: "獲取活躍持倉信息"
sidebar_position: 7
sidebar_label: "獲取活躍持倉信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對（不傳時查詢所有交易對的持倉信息） |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/user/v1/getMarketConfig");
	System.out.println(text);
}
```

**Response**

```json
{
  "error": {
    "args": [],
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
      "autoMargin": false, // 是否自動追加保證金
      "availableCloseSize": 0, // 可平倉數量（基礎幣）
      "breakPrice": 0, // 爆倉價格
      "calMarkPrice": 0, // 計算標記價格
      "closeOrderSize": 0, // 平倉掛單數量（基礎幣）
      "contractType": "", // 合約類型：PERPETUAL（永續合約）、PREDICT（預測合約）
      "entryPrice": 0, // 開倉均價
      "floatingPL": 0, // 未實現盈虧
      "isolatedMargin": 0, // 逐倉保證金
      "leverage": 0, // 槓桿倍數
      "openOrderMarginFrozen": 0, // 開倉訂單保證金佔用
      "openOrderSize": 0, // 開倉訂單佔用
      "positionSide": "", // 持倉方向
      "positionSize": 0, // 持倉數量（基礎幣）
      "positionType": "", // 倉位類型：CROSSED（全倉）；ISOLATED（逐倉）
      "profitId": 0, // 止盈止損id
      "realizedProfit": 0, // 已實現盈虧
      "symbol": "", // 交易對
      "triggerPriceType": "", // 觸發價格類型 1、指數價格2：標記價格（合理價格）；3：最新價
      "triggerProfitPrice": 0, // 止盈觸發價
      "triggerStopPrice": 0, // 止損觸發價
      "welfareAccount": true
    }
  ],
  "returnCode": 0
}
```
