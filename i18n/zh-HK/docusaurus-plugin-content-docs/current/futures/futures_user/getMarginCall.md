---
title: "獲取持倉爆倉信息"
sidebar_position: 18
sidebar_label: "獲取持倉爆倉信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position/break-list`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對（不傳時查詢所有交易對的持倉爆倉信息） |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/az/future/user/v1/position/break-list");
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
      "breakPrice": 0,    //爆倉價格,0代表不爆倉
      "calMarkPrice": 0,  //計算標記價格
      "contractType": "", //合約類型：PERPETUAL(永續合約)、PREDICT(預測合約)
      "entryPrice": 0,    //開倉均價
      "isolatedMargin": 0,//逐倉保證金
      "leverage": 0,      //槓桿倍數
      "positionSide": "", //持倉方向
      "positionSize": 0,  //持倉數量（基礎幣）
      "positionType": "", //倉位類型:CROSSED(全倉);ISOLATED(逐倉)
      "symbol": ""        //交易對
    }
  ],
  "returnCode": 0
}
```
