---
title: "獲取合約信息"
sidebar_position: 1
sidebar_label: "獲取合約信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v1/public/cg/contracts`</span>

Note：這個方法不需要簽名.

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/market/v1/public/cg/contracts");
	System.out.println(text);
}
```

**Response**

```json
[{
    "id": 123, 
    "ask": "1817.32",                 //當前最低價
    "base_currency": "ETH",           //標的幣種，比如 BTC
    "base_volume": "13267684284",     //24小時交易量
    "bid": "1817.31",                 //當前最高價
    "contractSize": 10,               //合約面值
    "end_timestamp": 253402099200000, //該衍生品的終結時間
    "funding_rate": "-0.03",          //資金費率
    "high": "1828.89",                //24小時最高成交價
    "index_currency": "USD",          //指數的基礎幣種
    "index_name": "ETH-USD",          //基礎指數的名稱
    "index_price": "1816.61",         //基礎指數價格
    "last_price": "1817.31",          //最新價格
    "low": "1778.65",                 //24小時最低成交價
    "mark_price": "1817.05",          //標記價格
    "next_funding_rate": "-0.03",     //預計下一個資金費率
    "next_funding_rate_timestamp":1698681600000,  //下一個資金費率時間
    "open_interest": "2419347630",    //24小時合約持倉量
    "product_type": "Futures",        //產品類型
    "recent_24h_change": "0.0123",    //24小時漲跌幅
    "start_timestamp": 1651328033000, //該衍生品的開始時間
    "symbol": "eth_usd",
    "target_currency": "USD",         //報價幣種
    "target_volume": "73698647.51054371",  //24小時交易量
    "ticker_id": "ETH-USD",           //代碼標識符
    "underlyingType": 1,              //標的類型，幣本位，u本位
    "collection_internal": 1          //收取時間間隔（小時）
  }]
```
