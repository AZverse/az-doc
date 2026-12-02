---
title: "獲取持倉信息（做市商）"
sidebar_position: 20
sidebar_label: "獲取持倉信息（做市商）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/positions`</span>

#### **備註**

僅供做市商使用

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
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
        "symbol": "btc_usdt",        //交易對
        "positionType": "CROSSED",   //持倉模式
        "positionSide": "LONG",      //持倉方向
        "leverage": 20,              //槓桿倍數
        "positionSize": "7000",      //持倉頭寸數量（基礎幣）
        "closeOrderSize": "0",
        "availableCloseSize": "7000",  //可平倉數量（基礎幣）
        "entryPrice": "110000",        //開倉均價
        "openOrderSize": "0", 
        "isolatedMargin": "3850",      //持倉佔用保證金
        "openOrderMarginFrozen": "0",
        "realizedProfit": "880.05305855",  //已實現盈虧
        "closeProfit": "0",
        "totalFee": "-77.846426",
        "totalFundFee": "5857.22457151",   //已收取資金費率
        "contractSize": "0.0001",
        "markPrice": "106896.5",           //最新標記價格
        "updatedTime": "1762221600282"
    }
  ],
  "returnCode": 0
}
```
