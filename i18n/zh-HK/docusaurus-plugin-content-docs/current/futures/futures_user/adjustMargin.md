---
title: "修改保證金"
sidebar_position: 10
sidebar_label: "修改保證金"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/user/v1/position/margin`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| margin | `number` | true | N/A | 數量 |  |
| positionSide | `string` | true | N/A | 持倉方向：LONG;SHORT |  |
| type | `string` | true | N/A | 調整方向（ADD：增加逐倉保證金；SUB：減少逐倉保證金） | ADD;SUB |
| marginCoin | `string` | false | quoteCoin | 保證金幣種（可選，默認計價幣） |  |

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
  "result": {},
  "returnCode": 0
}
```
