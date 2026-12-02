---
title: "builder历史订单查询"
sidebar_position: 11
sidebar_label: "builder历史订单查询"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/builder-order/list-history`</span>

#### **限流规则**
10/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| address | `string` | false |  | 用户钱包地址 |  |
| fromId | `number` | false |  | 起始ID |  |
| direction | `string` | false |  | 查询方向:PREV, NEXT |  |
| limit | `number` | false | 20 | 限制数量,最大100 |  |
| startTime | `number` | false |  | 开始时间 eg:1657682804112 |  |
| endTime | `number` | false |  | 结束时间 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,
    "hasNext": true,
    "items": [   //内容信息参考单笔获取订单接口
      {
        "address": "0x0804ff769413ffc61e1125af5fbef7bedf26b6eb",  //用户钱包地址
        "symbol": "mathbb_usdt",
        "orderId": "587922216896613953",
        "clientOrderId": "o_2017622144220921857",
        "baseCurrency": "mathbb",
        "quoteCurrency": "usdt",
        "side": "BUY",
        "type": "LIMIT",
        "timeInForce": "GTC",
        "price": "2.0500",
        "origQty": "0.1482",
        "origQuoteQty": "0.30381",
        "executedQty": "0.1482",
        "tradeBase": "0.1482",      //成交标的(成交数量)
        "tradeQuote": "0.30120168", //成交报价(成交金额)
        "avgPrice": "2.0324",
        "fee": "0.0001",
        "builderFee": "0",
        "symbolType": "normal",
        "closed": true,
        "state": "FILLED",
        "time": 1769873579574,
        "updatedTime": 1769873579620
      }
    ]
  }
}
```
