---
title: "获取上架和可交易的交易对配置信息"
sidebar_position: 4
sidebar_label: "获取上架和可交易的交易对配置信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/market/v3/public/symbol/list`</span>

注：**此方法不需要签名**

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
    "time": 1662444177871,                        //时间
    "version": "7cd2cfab0dc979339f1de904bd90c9cb", //版本(回传为请求参数,与响应版本一致时不返回列表)
    "symbols": [
              {
                "id": 110,
                "symbol": "btc_usdt",                      //交易对
                "symbolGroupId": 1,
                "pair": "btc_usdt",                        //标的交易对
                "contractType": "PERPETUAL",               //合约类型，永续
                "productType": "perpetual",                //合约类型，perpetual
                "underlyingType": "U_BASED",               //标的类型，币本位，u本位
                "tradeSwitch": true,                       //交易对开关
                "openSwitch": true,
                "isDisplay": true,                         //是否展示
                "isBlack": false,                          //是否对当前builder黑名单
                "isOpenApi": true,                         //是否支持OpenApi
                "state": 0,                                //状态
                "initLeverage": 20,                        //初始杠杆倍数
                "initPositionType": "CROSSED",             //初始仓位类型
                "baseCoin": "btc",                         //标的资产
                "spotCoin": "BTC",
                "quoteCoin": "usdt",                       //报价资产
                "baseCoinPrecision": 8,                    //标的币种精度
                "baseCoinDisplayPrecision": 5,             //标的币种显示精度
                "quoteCoinPrecision": 8,                   //报价币种精度
                "quoteCoinDisplayPrecision": 4,            //报价币种显示精度
                "quantityPrecision": 0,                    //数量精度
                "pricePrecision": 1,                       //价格精度
                "supportOrderType": "LIMIT,MARKET",        //支持订单类型
                "supportTimeInForce": "GTC,FOK,IOC,GTX",   //支持有效方式
                "supportEntrustType": "TAKE_PROFIT,STOP,TAKE_PROFIT_MARKET,STOP_MARKET,TRAILING_STOP_MARKET",   //支持计划委托类型
                "supportPositionType": "CROSSED,ISOLATED", //支持仓位类型
                "minQty": "1",                             //最小数量
                "minNotional": "0.1",                      //最小名义价值
                "maxNotional": "10000000",                 //最大名义价值
                "multiplierDown": "0.1",                   //限价卖单下限百分比
                "multiplierUp": "0.1",                     //限价买单价格上限百分比
                "maxOpenOrders": 20000000,                 //最多open订单
                "maxEntrusts": 20000000,                   //最多open条件单
                "makerFee": "0.0002",                      //maker手续费
                "takerFee": "0.00065",                     //手续费
                "liquidationFee": "0.015",                 //强平手续费
                "marketTakeBound": "0.2",                  //市价单最多价格偏离
                "depthPrecisionMerge": 6,                  //盘口精度合并
                "labels": [],                              //标签
                "onboardDate": 1651327201000,              //上线时间
                "enName": "BTCUSDT",                       //合约英文名称
                "cnName": "BTCUSDT ",                      //合约中文名称
                "displayNames": {                          //i18n展示名(键=语言码,en恒在)
                    "en": "BTCUSDT"
                },
                "minStepPrice": "0.1",                     //最小价格变动单位
                "minPrice": "108600.0",                    //合约价格下限
                "maxPrice": "114308.1",                    //合约价格上限
                "cnDesc": "cn btc",                        //合约中文描述
                "enDesc": "en en",                         //合约英文描述
                "plates": [                                //板块
                    52
                ],
                "fastTrackCallbackRate1": "0.01",          //跟踪委托-快捷回调率1
                "fastTrackCallbackRate2": "0.02",          //跟踪委托-快捷回调率2
                "minTrackCallbackRate": "0.002",           //跟踪委托-最小回调率
                "maxTrackCallbackRate": "0.1",             //跟踪委托-最大回调率
                "latestPriceDeviation": 0.01,              //最新价格与标记价格偏离
                "marketOpenTakeBound": 0.005,              //市价开偏离比例
                "marketCloseTakeBound": 0.05,              //市价平偏离比例
                "builderWhiteList": null,                  //builder白名单
                "builderBlackList": null                   //builder黑名单
              }
            ]
  }
}
```
