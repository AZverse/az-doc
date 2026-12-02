---
title: "查询未完成订单（做市商）"
sidebar_position: 9
sidebar_label: "查询未完成订单（做市商）"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/cache/v1/open-orders`</span>

#### **备注**

仅供做市商使用

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | true | N/A | 交易对 |  |
| size | `integer` | false | 20 | 单页数 |  |
| fromId | `integer` | false | N/A | 分页fromId，默认排序按照 orderId |  |

**Java**

```java
public void getMarketConfig() {
	String text = HttpUtil.get(URL + "/data/api/az/future/trade/v1/getMarketConfig");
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
  "result": {
    "total": 7,
    "size": 7,
    "content": [
      { 
              "orderId": "555841481206904320",   //订单id
              "clientOrderId": "123",            //自定义id
              "symbol": "btc_usdt",              //交易对
              "state": "NEW",                    //订单状态 NEW,PLACED,PARTIALLY_FILLED
              "contractSize": 0.000100000000,    //合约面值
              "orderType": "LIMIT",              //订单类型
              "orderSide": "BUY",                //买卖方向
              "positionSide": "LONG",            //持仓方向
              "positionType": "CROSSED",         //仓位类型
              "timeInForce": "GTC",              //有效类型
              "price": "90000",                  //委托价格
              "origQty": "10000",                //数量（币）
              "avgPrice": null,                  //平均价格
              "executedQty": "0",                //已成交数量（币）
              "marginFrozen": "4554",            //占用保证金
              "leverage": 20,                    //下单时杠杠
              "openPrice": null,
              "closeProfit": "0",                //已实现盈亏
              "createdTime": 1762224936156,
              "updatedTime": 1762224936227,
              "markPrice": "106524.9"            //订单上的标记价格
      }
    ],
    "page": 0,
    "ps": 0,
    "total": 0
  },
  "returnCode": 0
}
```
