---
title: "查詢歷史跟蹤委託（非活躍）"
sidebar_position: 19
sidebar_label: "查詢歷史跟蹤委託（非活躍）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/entrust/track-list-history`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| direction | `string` | false | NEXT | 方向（PREV:上一頁；NEXT:下一頁） | PREV;NEXT |
| limit | `integer` | false | 10 | 條數 |  |
| id | `integer` | false | N/A |  |  |
| endTime | `integer` | false | N/A | 結束時間 |  |
| startTime | `integer` | false | N/A | 起始時間 |  |
| symbol | `string` | false | N/A | 交易對 |  |

**Java**

```java
public void getTrackDetail() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/entrust/track-list-history");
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
    "hasNext": true,               //是否有下一頁
    "hasPre": true,                //是否有上一頁
    "items": [
      {
        "activationPrice": 0,      //激活價格，如果沒有配置，則用當前價格爲激活價格
        "avgPrice": 0,             //實際成交均價
        "callback": "",            //回調幅度配置 1比例 2固定
        "callbackVal": 0,          //回調幅度配置值，大於0
        "configActivation": false, //是否配置激活價格
        "createdTime": 0,          //創建時間
        "currentPrice": 0,         //下單時對應類型的實時價格，激活價格和下單行情價格比較，判斷激活價格的方向
        "desc": "",                //描述，撤銷、委託失敗等描述
        "executedQty": 0,          //實際成交數量
        "orderSide": "",           //買賣方向
        "ordinary": true,          //
        "origQty": 0,              //數量（base 幣）
        "positionSide": "",        //持倉方向
        "price": 0,                //訂單價格
        "state": "",               //訂單狀態 NOT_ACTIVATION: 未激活；NOT_TRIGGERED：新建委託（未觸發）；TRIGGERING：觸發中；TRIGGERED：已觸發；USER_REVOCATION：用戶撤銷；PLATFORM_REVOCATION：平臺撤銷（拒絕）；EXPIRED：已過期;DELEGATION_FAILED: 委託失敗
        "stopPrice": 0,            //觸發價格
        "symbol": "",              //交易對
        "trackId": 0,              //跟蹤委託id
        "triggerPriceType": "",    //觸發價格類型
        "updatedTime": 0           //更新時間
      }
    ]
  },
  "returnCode": 0
}
```
