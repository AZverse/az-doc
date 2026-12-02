---
title: "下单"
sidebar_position: 1
sidebar_label: "下单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/create`</span>

#### **OrigQty 计算公式**

###### **公式**  

 origQty = (Balance * Percent * Leverage ) / Mark_price

###### **解释**

    Balance : (walletBalance - openOrderMarginFrozen) , api: /az/future/user/v1/compat/balance/list  

    Percent : 用户输入 , 例如: 0.2 

    Leverage : 杠杆倍数 , 例如: 20 

    Mark_price : 市场标记价格 , 例如: 88888 (btc_usdt) 

    baseCoinPrecision : origQty（币量）保留的小数精度 , api: /az/future/market/v1/public/symbol/detail  

###### **举例**
 10000 * 0.2 * 20 / 88888 = 0.45 (按 baseCoinPrecision 保留精度)

#### **限流规则**
200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `string` | false | N/A | 自定义订单id |  |
| symbol | `string` | true |  | 交易对 |  |
| orderSide | `string` | true | N/A | 买卖方向：BUY;SELL | BUY;SELL |
| orderType | `string` | true | N/A | 订单类型：LIMIT；MARKET | LIMIT；MARKET |
| origQty | `number` | true | N/A | 数量（币） |  |
| price | `number` | false | N/A | 价格 |  |
| timeInForce | `string` | false | GTC | 有效方式：GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL | GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL |
| triggerProfitPrice | `number` | false | N/A | 止盈价 |  |
| triggerStopPrice | `number` | false | N/A | 止损价 |  |
| positionSide | `string` | true | N/A | 仓位方向：LONG;SHORT | LONG;SHORT |

**Java**

```java
public void getKLine() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getKLine?market=btc_usdt&type=1min&since=0");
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
  "result": "554845056780618880",  //订单id
  "returnCode": 0
}
```
