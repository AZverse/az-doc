---
title: "查詢止盈止損"
sidebar_position: 10
sidebar_label: "查詢止盈止損"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/profit-list`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對（不傳時撤銷所有交易對） |  |
| page | `integer` | false | 1 | 頁碼 |  |
| size | `integer` | false | 10 | 單頁數 |  |
| startTime | `integer` | false | N/A | 開始時間 |  |
| endTime | `integer` | false | N/A | 結束時間 |  |
| state | `string` | true | N/A | 委託狀態 NOT_TRIGGERED：新建委託（未觸發）；TRIGGERING：觸發中；TRIGGERED：已觸發；USER_REVOCATION：用戶撤銷；PLATFORM_REVOCATION：平臺撤銷（拒絕）；EXPIRED：已過期；UNFINISHED：未完成；HISTORY：（歷史） | NOT_TRIGGERED;TRIGGERING;TRIGGERED;USER_REVOCATION;PLATFORM_REVOCATION;EXPIRED;UNFINISHED;HISTORY |
| positionType | `string` | false | N/A | 倉位模式：CROSSED(全倉);ISOLATED(逐倉) | CROSSED;ISOLATED |
| positionSide | `string` | false | N/A | 倉位方向：LONG(多倉);SHORT(空倉) | LONG;SHORT |
| closeType | `string` | false | N/A | TPSL平倉類型：FIXED(固定倉位);ALL(全部倉位) | FIXED;ALL |
| sortType | `string` | false | N/A | TPSL排序方式：CTIME(委託時間);TP_PRICE(止損觸發價格);SL_PRICE(止盈觸發價格) | CTIME;TP_PRICE;SL_PRICE |
| sortDirection | `string` | false | N/A | TPSL排序方向：ASC(升序);DESC(降序) | ASC;DESC |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getMarketConfig");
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
  "result": {
    "items": [
      {
        "profitId": 0, //委託id
        "symbol": "", //交易對
        "positionSide": "", //倉位方向
        "origQty": 0, //數量（base 幣）
        "leverage": 0, //槓桿倍數
        "triggerPriceType": "", //觸發價格類型
        "triggerProfitPrice": 0, //止盈價格
        "triggerStopPrice": 0, //止損價格
        "entryPrice": 0, //開倉均價
        "positionSize": 0, //持倉數量（base 幣）
        "isolatedMargin": 0, //逐倉保證金
        "executedQty": 0, //實際成交
        "avgPrice": 0, //實際成交均價
        "positionType": "", //倉位類型
        "delegateQty": 0, //實際委託數量
        "delegatePrice": 0, //實際委託價格
        "profitDelegateOrderType": "", //止盈委託訂單類型
        "profitDelegateTimeInForce": "", //止盈委託有效方式
        "profitDelegatePrice": 0, //止盈委託委託價格
        "stopDelegateOrderType": "", //止損委託訂單類型
        "stopDelegateTimeInForce": "", //止損委託有效方式
        "stopDelegatePrice": 0, //止損委託價格
        "closeType": "", //平倉類型：FIXED 固定 ALL 全部
        "state": "", //訂單狀態 NOT_TRIGGERED：新建委託（未觸發）；TRIGGERING：觸發中；TRIGGERED：已觸發；USER_REVOCATION：用戶撤銷；PLATFORM_REVOCATION：平臺撤銷（拒絕）；EXPIRED：已過期；DELEGATION_FAILED：委託失敗
        "desc": "", //描述，撤銷、委託失敗等描述
        "triggerPriceSide": "", //實際觸發方式：PROFIT 止盈觸發,STOP 止損觸發
        "createdTime": 0, //時間
        "updatedTime": 0, //最後變更時間
        "sourceType": "" //來源
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
