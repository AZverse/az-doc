---
title: "獲取用戶賬務流水"
sidebar_position: 5
sidebar_label: "獲取用戶賬務流水"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/bills`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易對 |  |
| direction | `string` | false | NEXT | 方向（PREV:上一頁；NEXT:下一頁） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 條數 |  |
| startTime | `integer` | false | N/A | 起始時間 |  |
| endTime | `integer` | false | N/A | 結束時間 |  |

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
  "result": {
    "hasNext": false, //是否有下一頁
    "hasPrev": false, //是否有上一頁
    "items": [ //數據列表
      {
        "afterAmount": 0, //變動後餘額
        "amount": 0, //數量
        "coin": "", //幣種
        "createdTime": 0, //時間
        "id": 0, //id
        "side": "", //ADD:劃入;SUB:轉出
        "accountId": 0, //賬戶id
        "bonus": 0, //體驗金數量
        "bonusDisRate": 0, //體驗金抵扣比例
        "positionType": "", //倉位類型：CROSSED;ISOLATED
        "symbol": "", //交易對
        "type": "" //EXCHANGE:劃轉;CLOSE_POSITION:平倉盈虧;TAKE_OVER:倉位接管;QIANG_PING_MANAGER:強平管理費（手續費）;FUND:資金費用;FEE:手續費 (開倉、平倉、強平);ADL:自動減倉;TAKE_OVER:倉位接管MERGE:倉位合併
      }
    ]
  },
  "returnCode": 0
}
```
