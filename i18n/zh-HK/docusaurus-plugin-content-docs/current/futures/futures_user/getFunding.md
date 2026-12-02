---
title: "獲取資金費用"
sidebar_position: 6
sidebar_label: "獲取資金費用"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/balance/funding-rate-list`</span>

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
        "cast": 0, //資金費用
        "coin": "", //幣種
        "createdTime": 0, //時間
        "id": 0, //id
        "positionSide": "", //方向
        "symbol": "" //交易對
      }
    ]
  },
  "returnCode": 0
}
```
