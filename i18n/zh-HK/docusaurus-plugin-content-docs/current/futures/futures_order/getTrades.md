---
title: "查詢成交明細"
sidebar_position: 1.1
sidebar_label: "查詢成交明細"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/trade-list`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | 訂單id |  |
| symbol | `string` | false | N/A | 交易對 |  |
| startTime | `integer` | false | N/A | 起始時間 |  |
| endTime | `integer` | false | N/A | 結束時間 |  |
| fromId | `string` | false |  | 上次開始分頁的Id，即記錄的主鍵id |  |
| direction | `string` | false | NEXT | 分頁方向 | NEXT：下一頁，PREV：上一頁 |
| size | `int` | false | 10 | 每頁記錄數，最大不超過100 | 1<=limit<=100 |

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
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "hasPrev": false,
        "hasNext": false,
        "items": [
            {
                "id": "123",                     //Id
                "orderId": "551497070209712960", //訂單id
                "execId": "551497070368784451",  //成交id
                "symbol": "btc_usdt",            //交易對
                "quantity": "4",                 //成交數量（幣）
                "price": "108460.5",             //成交價格
                "fee": "0.02603052",             //手續費
                "feeCoin": "usdt",               //手續費幣種
                "timestamp": 1761189147896,      //時間戳
                "takerMaker": "TAKER",           
                "orderSide": "BUY",              //買賣方向
                "positionSide": "LONG",          //持倉方向
                "oppositeUserId": "3726765",     //對手方用戶id
                "oppositeOrderId": "55149707"    //對手方訂單id
            }
        ]
  }
}
```
