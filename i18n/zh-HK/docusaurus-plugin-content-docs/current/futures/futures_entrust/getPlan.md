---
title: "查詢計劃委託"
sidebar_position: 4
sidebar_label: "查詢計劃委託"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/plan-list`</span>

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
        "clientOrderId": "", //自定義訂單id
        "closePosition": false, //是否觸發全平
        "createdTime": 0, //創建時間
        "entrustId": 0, //委託id
        "entrustType": "", //委託類型
        "marketOrderLevel": 0, //市價最優檔
        "orderSide": "", //買賣方向
        "ordinary": true,
        "origQty": 0, //數量（base 幣）
        "positionSide": "", //持倉方向
        "price": 0, //訂單價格
        "state": "", //訂單狀態 NOT_TRIGGERED：新建委託（未觸發）；TRIGGERING：觸發中；TRIGGERED：已觸發；USER_REVOCATION：用戶撤銷；PLATFORM_REVOCATION：平臺撤銷（拒絕）；EXPIRED：已過期
        "stopPrice": 0, //觸發價格
        "symbol": "", //交易對
        "timeInForce": "", //有效方式
        "triggerPriceType": "", //觸發價格類型
        "updatedTime": 0, //更新時間
        "executedQty": 0, //實際成交數量（base 幣）
        "avgPrice": 0, //實際成交均價
        "delegateTriggerPriceType": "", //止盈止損觸發價格類型
        "triggerProfitPrice": 0, //止盈觸發價
        "triggerStopPrice": 0, //止損觸發價
        "profitDelegateOrderType": "", //止盈委託訂單類型
        "profitDelegateTimeInForce": "", //止盈委託有效方式
        "profitDelegatePrice": 0, //止盈委託委託價格
        "stopDelegateOrderType": "", //止損委託訂單類型
        "stopDelegateTimeInForce": "", //止損委託有效方式
        "stopDelegatePrice": 0, //止損委託價格
        "reverseOpenExecutedQty": 0, //反手開倉實際成交數量（base 幣）
        "reverseOpenAvgPrice": 0, //反手開倉實際成交均價
        "reverseOrderId": 0, //反手訂單id
        "reverseOpenOrderId": 0 //反手開倉訂單id
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
