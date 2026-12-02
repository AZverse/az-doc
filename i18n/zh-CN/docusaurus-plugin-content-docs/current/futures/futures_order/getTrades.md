---
title: "查询成交明细"
sidebar_position: 1.1
sidebar_label: "查询成交明细"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/future/trade/v1/order/trade-list`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| orderId | `integer` | false | N/A | 订单id |  |
| symbol | `string` | false | N/A | 交易对 |  |
| startTime | `integer` | false | N/A | 起始时间 |  |
| endTime | `integer` | false | N/A | 结束时间 |  |
| fromId | `string` | false |  | 上次开始分页的Id，即记录的主键id |  |
| direction | `string` | false | NEXT | 分页方向 | NEXT：下一页，PREV：上一页 |
| size | `int` | false | 10 | 每页记录数，最大不超过100 | 1<=limit<=100 |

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
  "msgInfo": "success",
  "returnCode": 0,
  "result": {
        "hasPrev": false,
        "hasNext": false,
        "items": [
            {
                "id": "123",                     //Id
                "orderId": "551497070209712960", //订单id
                "execId": "551497070368784451",  //成交id
                "symbol": "btc_usdt",            //交易对
                "quantity": "4",                 //成交数量（币）
                "price": "108460.5",             //成交价格
                "fee": "0.02603052",             //手续费
                "feeCoin": "usdt",               //手续费币种
                "timestamp": 1761189147896,      //时间戳
                "takerMaker": "TAKER",           
                "orderSide": "BUY",              //买卖方向
                "positionSide": "LONG",          //持仓方向
                "oppositeUserId": "3726765",     //对手方用户id
                "oppositeOrderId": "55149707"    //对手方订单id
            }
        ]
  }
}
```
