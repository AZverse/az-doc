---
title: "獲取交易對的k線信息"
sidebar_position: 15
sidebar_label: "獲取交易對的k線信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/kline`</span>

注：**此方法不需要簽名**

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易對 |  |
| interval | `string` | true | N/A | 時間間隔 | 1m;3m;5m;15m;30m;1h;2h;4h;6h;8h;12h;1d;2d;3d;1w;1M |
| startTime | `integer` | false | 當前時間 | 起始時間 |  |
| endTime | `integer` | false | 當前時間 | 結束時間 |  |
| limit | `integer` | false | 500 | 限制條數 |  |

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
  "result": [
    {
        "s": "btc_usdt",    //交易對
        "p": "btc_usdt",    //交易對pair
        "t": 1761981840000, //時間戳
        "o": "110099.8",    //開始價
        "c": "110134.7",    //結束價
        "h": "110134.8",    //最高價
        "l": "110089.3",    //最低價
        "a": "2998",        //成交量
        "v": "33010.77054"  //成交額
    }
  ]
}
```
