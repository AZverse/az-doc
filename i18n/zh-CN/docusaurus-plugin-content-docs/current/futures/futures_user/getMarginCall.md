---
title: "获取持仓爆仓信息"
sidebar_position: 18
sidebar_label: "获取持仓爆仓信息"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/user/v1/position/break-list`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对（不传时查询所有交易对的持仓爆仓信息） |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/az/future/user/v1/position/break-list");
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
      "breakPrice": 0,    //爆仓价格,0代表不爆仓
      "calMarkPrice": 0,  //计算标记价格
      "contractType": "", //合约类型：PERPETUAL(永续合约)、PREDICT(预测合约)
      "entryPrice": 0,    //开仓均价
      "isolatedMargin": 0,//逐仓保证金
      "leverage": 0,      //杠杆倍数
      "positionSide": "", //持仓方向
      "positionSize": 0,  //持仓数量（基础币）
      "positionType": "", //仓位类型:CROSSED(全仓);ISOLATED(逐仓)
      "symbol": ""        //交易对
    }
  ],
  "returnCode": 0
}
```
