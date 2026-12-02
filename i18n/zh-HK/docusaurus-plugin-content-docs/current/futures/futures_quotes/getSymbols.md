---
title: "獲取上架和可交易的交易對配置信息"
sidebar_position: 4
sidebar_label: "獲取上架和可交易的交易對配置信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v3/public/symbol/list`</span>

注：**此方法不需要簽名**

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
    "time": 1662444177871,                        //時間
    "version": "7cd2cfab0dc979339f1de904bd90c9cb", //版本(回傳爲請求參數,與響應版本一致時不返回列表)
    "symbols": [
              {
                "id": 110,
                "symbol": "btc_usdt",                      //交易對
                "symbolGroupId": 1,
                "pair": "btc_usdt",                        //標的交易對
                "contractType": "PERPETUAL",               //合約類型，永續
                "productType": "perpetual",                //合約類型，perpetual
                "underlyingType": "U_BASED",               //標的類型，幣本位，u本位
                "tradeSwitch": true,                       //交易對開關
                "openSwitch": true,
                "isDisplay": true,                         //是否展示
                "isBlack": false,                          //是否對當前builder黑名單
                "isOpenApi": true,                         //是否支持OpenApi
                "state": 0,                                //狀態
                "initLeverage": 20,                        //初始槓桿倍數
                "initPositionType": "CROSSED",             //初始倉位類型
                "baseCoin": "btc",                         //標的資產
                "spotCoin": "BTC",
                "quoteCoin": "usdt",                       //報價資產
                "baseCoinPrecision": 8,                    //標的幣種精度
                "baseCoinDisplayPrecision": 5,             //標的幣種顯示精度
                "quoteCoinPrecision": 8,                   //報價幣種精度
                "quoteCoinDisplayPrecision": 4,            //報價幣種顯示精度
                "quantityPrecision": 0,                    //數量精度
                "pricePrecision": 1,                       //價格精度
                "supportOrderType": "LIMIT,MARKET",        //支持訂單類型
                "supportTimeInForce": "GTC,FOK,IOC,GTX",   //支持有效方式
                "supportEntrustType": "TAKE_PROFIT,STOP,TAKE_PROFIT_MARKET,STOP_MARKET,TRAILING_STOP_MARKET",   //支持計劃委託類型
                "supportPositionType": "CROSSED,ISOLATED", //支持倉位類型
                "minQty": "1",                             //最小數量
                "minNotional": "0.1",                      //最小名義價值
                "maxNotional": "10000000",                 //最大名義價值
                "multiplierDown": "0.1",                   //限價賣單下限百分比
                "multiplierUp": "0.1",                     //限價買單價格上限百分比
                "maxOpenOrders": 20000000,                 //最多open訂單
                "maxEntrusts": 20000000,                   //最多open條件單
                "makerFee": "0.0002",                      //maker手續費
                "takerFee": "0.00065",                     //手續費
                "liquidationFee": "0.015",                 //強平手續費
                "marketTakeBound": "0.2",                  //市價單最多價格偏離
                "depthPrecisionMerge": 6,                  //盤口精度合併
                "labels": [],                              //標籤
                "onboardDate": 1651327201000,              //上線時間
                "enName": "BTCUSDT",                       //合約英文名稱
                "cnName": "BTCUSDT ",                      //合約中文名稱
                "displayNames": {                          //i18n展示名(鍵=語言碼,en恆在)
                    "en": "BTCUSDT"
                },
                "minStepPrice": "0.1",                     //最小价格變動單位
                "minPrice": "108600.0",                    //合約價格下限
                "maxPrice": "114308.1",                    //合約價格上限
                "cnDesc": "cn btc",                        //合約中文描述
                "enDesc": "en en",                         //合約英文描述
                "plates": [                                //板塊
                    52
                ],
                "fastTrackCallbackRate1": "0.01",          //跟蹤委託-快捷回調率1
                "fastTrackCallbackRate2": "0.02",          //跟蹤委託-快捷回調率2
                "minTrackCallbackRate": "0.002",           //跟蹤委託-最小回調率
                "maxTrackCallbackRate": "0.1",             //跟蹤委託-最大回調率
                "latestPriceDeviation": 0.01,              //最新價格與標記價格偏離
                "marketOpenTakeBound": 0.005,              //市價開偏離比例
                "marketCloseTakeBound": 0.05,              //市價平偏離比例
                "builderWhiteList": null,                  //builder白名單
                "builderBlackList": null                   //builder黑名單
              }
            ]
  }
}
```
