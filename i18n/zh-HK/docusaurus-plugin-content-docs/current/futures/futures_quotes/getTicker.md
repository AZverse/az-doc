---
title: "獲取指定交易對的行情信息"
sidebar_position: 7
sidebar_label: "獲取指定交易對的行情信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker`</span>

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
        "s": "btc_usdt",        //交易對
        "o": "109658.1",        //24小時前第一筆成交價
        "c": "109981.3",        //最新價
        "h": "114308.1",        //24小時最高價
        "l": "108600.0",        //24小時最低價
        "v": "3128038",         //24小時成交量(base 數量)
        "uv": "34412784.72516", //24小時成交額(quote 金額)
        "r": "0.0029",          //24小時漲跌幅
        "bp": "110044.9",       //買一價
        "bq": "9667",           //買一量
        "ap": "110045.0",       //賣一價
        "aq": "13619",          //賣一量
        "ix": "109980.5",       //指數價格
        "mx": "109981.0",       //標記價格
        "ts": 1761978054921     //時間
  }
}
```
