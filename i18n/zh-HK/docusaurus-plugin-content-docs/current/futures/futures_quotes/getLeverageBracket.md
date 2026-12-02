---
title: "查詢單個交易對槓桿分層"
sidebar_position: 5
sidebar_label: "查詢單個交易對槓桿分層"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/leverage/bracket/detail`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |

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
    "symbol": "btc_usdt",
    "leverageBrackets": [
          {
            "symbol": "btc_usdt",       //交易對
            "bracket": 1,               //檔位
            "maxNominalValue": "50000", //該層最大名義價值
            "maintMarginRate": "0.004", //維持保證金率
            "startMarginRate": "0.008", //起始保證金率
            "maxStartMarginRate": "0.05", //最大起始保證金率
            "maxLeverage": "125",       //最大槓桿倍數
            "minLeverage": "1"          //最小槓桿倍數
          }
    ]
  }
}
```
