---
title: "获取活跃持仓信息"
sidebar_position: 7
sidebar_label: "获取活跃持仓信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position`</span>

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
    "args": [],
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": [
    {
      "autoMargin": false, // 是否自动追加保证金
      "availableCloseSize": 0, // 可平仓数量（基础币）
      "breakPrice": 0, // 爆仓价格
      "calMarkPrice": 0, // 计算标记价格
      "closeOrderSize": 0, // 平仓挂单数量（基础币）
      "contractType": "", // 合约类型：PERPETUAL（永续合约）、PREDICT（预测合约）
      "entryPrice": 0, // 开仓均价
      "floatingPL": 0, // 未实现盈亏
      "isolatedMargin": 0, // 逐仓保证金
      "leverage": 0, // 杠杆倍数
      "openOrderMarginFrozen": 0, // 开仓订单保证金占用
      "openOrderSize": 0, // 开仓订单占用
      "positionSide": "", // 持仓方向
      "positionSize": 0, // 持仓数量（基础币）
      "positionType": "", // 仓位类型：CROSSED（全仓）；ISOLATED（逐仓）
      "profitId": 0, // 止盈止损id
      "realizedProfit": 0, // 已实现盈亏
      "symbol": "", // 交易对
      "triggerPriceType": "", // 触发价格类型 1、指数价格2：标记价格（合理价格）；3：最新价
      "triggerProfitPrice": 0, // 止盈触发价
      "triggerStopPrice": 0, // 止损触发价
      "welfareAccount": true
    }
  ],
  "returnCode": 0
}
```
