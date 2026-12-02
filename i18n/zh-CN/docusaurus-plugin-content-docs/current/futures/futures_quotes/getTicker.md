---
title: "获取指定交易对的行情信息"
sidebar_position: 7
sidebar_label: "获取指定交易对的行情信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/q/ticker`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |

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
        "s": "btc_usdt",        //交易对
        "o": "109658.1",        //24小时前第一笔成交价
        "c": "109981.3",        //最新价
        "h": "114308.1",        //24小时最高价
        "l": "108600.0",        //24小时最低价
        "v": "3128038",         //24小时成交量(base 数量)
        "uv": "34412784.72516", //24小时成交额(quote 金额)
        "r": "0.0029",          //24小时涨跌幅
        "bp": "110044.9",       //买一价
        "bq": "9667",           //买一量
        "ap": "110045.0",       //卖一价
        "aq": "13619",          //卖一量
        "ix": "109980.5",       //指数价格
        "mx": "109981.0",       //标记价格
        "ts": 1761978054921     //时间
  }
}
```
