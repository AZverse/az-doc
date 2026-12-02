---
title: "获取持仓信息（做市商）"
sidebar_position: 20
sidebar_label: "获取持仓信息（做市商）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/positions`</span>

#### **备注**

仅供做市商使用

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对（不传时查询所有交易对的持仓信息） |  |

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
  "result": [
    {
        "symbol": "btc_usdt",        //交易对
        "positionType": "CROSSED",   //持仓模式
        "positionSide": "LONG",      //持仓方向
        "leverage": 20,              //杠杆倍数
        "positionSize": "7000",      //持仓头寸数量（基础币）
        "closeOrderSize": "0",
        "availableCloseSize": "7000",  //可平仓数量（基础币）
        "entryPrice": "110000",        //开仓均价
        "openOrderSize": "0", 
        "isolatedMargin": "3850",      //持仓占用保证金
        "openOrderMarginFrozen": "0",
        "realizedProfit": "880.05305855",  //已实现盈亏
        "closeProfit": "0",
        "totalFee": "-77.846426",
        "totalFundFee": "5857.22457151",   //已收取资金费率
        "contractSize": "0.0001",
        "markPrice": "106896.5",           //最新标记价格
        "updatedTime": "1762221600282"
    }
  ],
  "returnCode": 0
}
```
