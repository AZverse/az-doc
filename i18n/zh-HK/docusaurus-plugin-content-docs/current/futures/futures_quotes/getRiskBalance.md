---
title: "獲取交易對風險基金餘額"
sidebar_position: 20
sidebar_label: "獲取交易對風險基金餘額"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/contract/risk-balance`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true |  | 交易對 |  |
| direction | `string` | false | NEXT | 方向（PREV:上一頁；NEXT:下一頁） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 條數 |  |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/getKLine?market=btc_usdt&type=1min&since=0");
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
        "hasPrev": false,                     //是否有上一頁
        "hasNext": true,                      //是否有下一頁
        "items": [
            {
                "id": "554744372432733187",   //id
                "coin": "usdt",               //幣種
                "amount": "-10624.3177",      //餘額
                "createdTime": 1761963365040  //時間戳
            }
        ]
  }
}
```
