---
title: "查詢未完成訂單（做市商）"
sidebar_position: 9
sidebar_label: "查詢未完成訂單（做市商）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/open-orders`</span>

#### **備註**

僅供做市商使用

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| size | `integer` | false | 20 | 單頁數 |  |
| fromId | `integer` | false | N/A | 分頁fromId，默認排序按照 orderId |  |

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
    "total": 7,
    "size": 7,
    "content": [
      { 
              "orderId": "555841481206904320",   //訂單id
              "clientOrderId": "123",            //自定義id
              "symbol": "btc_usdt",              //交易對
              "state": "NEW",                    //訂單狀態 NEW,PLACED,PARTIALLY_FILLED
              "contractSize": 0.000100000000,    //合約面值
              "orderType": "LIMIT",              //訂單類型
              "orderSide": "BUY",                //買賣方向
              "positionSide": "LONG",            //持倉方向
              "positionType": "CROSSED",         //倉位類型
              "timeInForce": "GTC",              //有效類型
              "price": "90000",                  //委託價格
              "origQty": "10000",                //數量（幣）
              "avgPrice": null,                  //平均價格
              "executedQty": "0",                //已成交數量（幣）
              "marginFrozen": "4554",            //佔用保證金
              "leverage": 20,                    //下單時槓槓
              "openPrice": null,
              "closeProfit": "0",                //已實現盈虧
              "createdTime": 1762224936156,
              "updatedTime": 1762224936227,
              "markPrice": "106524.9"            //訂單上的標記價格
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
