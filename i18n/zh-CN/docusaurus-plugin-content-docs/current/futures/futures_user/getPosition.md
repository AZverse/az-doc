---
title: "获取持仓信息"
sidebar_position: 7
sidebar_label: "获取持仓信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/position/list`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对（不传时查询所有交易对的持仓信息） |  |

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
      "autoMargin": false, //是否自动追加保证金
      "availableCloseSize": "0", //可平仓数量（基础币）
      "closeOrderSize": "0", //平仓挂单数量（基础币）
      "entryPrice": "0", //开仓均价
      "isolatedMargin": "0", //逐仓保证金
      "leverage": 0, //杠杆倍数
      "openOrderMarginFrozen": "0", //开仓订单保证金占用
      "positionSide": "", //持仓方向
      "positionSize": "0", //持仓数量（基础币）
      "positionType": "", //仓位类型
      "realizedProfit": "0", //已实现盈亏
      "contractType": "", //合约类型：PERPETUAL（永续合约），PREDICT（预测合约）
      "markPrice": "0", //标记价格
      "closeProfit": "0", //平仓盈亏
      "updatedTime": "0", //更新时间
      "symbol": "" //交易对
    }
  ],
  "returnCode": 0
}
```
