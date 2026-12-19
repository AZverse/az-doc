---
title: "批量下单"
sidebar_position: 5
sidebar_label: "批量下单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/spot/batch-order`</span>

#### **限流规则**
30/s/apikey

#### 请求参数

| 参数                 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
|--------------------| --- | --- | --- | - | --- |
| clientBatchId      | `string` | false |  | 客户端批次号，正则：^[a-zA-Z0-9_]{4,32}$ |  |
| items              | `array` | true |  | 数组，1-100 个 |  |
| item.symbol        | `string` | true |  | 交易对 |  |
| item.clientOrderId | `string` | false |  | 客户端ID，正则：^[a-zA-Z0-9_]{4,32}$ |  |
| item.side          | `string` | true |  | 订单方向 BUY-买,SELL-卖 |  |
| item.type          | `string` | true |  | 订单类型  LIMIT-限价,MARKET-市价 |  |
| item.timeInForce   | `string` | true |  | 有效方式  GTC,IOC,FOK,GTX |  |
| item.bizType       | `string` | true |  | 业务类型  SPOT-现货, PREDICTION-预测市场 |  |
| item.price         | `number` | false |  | 价格。现价必填; 市价不填 |  |
| item.quantity      | `number` | false |  | 数量。现价必填；市价按数量下单时必填 |  |
| item.quoteQty      | `number` | false |  | 金额。现价不填；市价按金额下单时必填 |  |
| item.outcome       | `number` | false |  | 预测市场结局资产[1=YES;2=NO]（bizType=PREDICTION 必填） |  |
| item.slippage      | `number` | false |  | RFQ 滑点。示例：0.01 |  |

**Request**

```json
{
  "clientBatchId": "51232",
  "items": [
    {
      "symbol": "BTC_USDT",
      "clientOrderId": "16559590087220001",
      "side": "BUY",
      "type": "LIMIT",
      "timeInForce": "GTC",
      "bizType": "SPOT",
      "price": 40000,
      "quantity": 2,
      "quoteQty": 80000
    }
  ]
}
```

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "batchId": "123",                       // 批次号 
    "items": [                              //订单集合
      {
        "index": "0",                       // 下标，从0开始 
        "clientOrderId": "123",             // 客户端订单ID 
        "orderId": "123",                   // 订单ID 
        "rejected": false,                  // 是否拒单 
        "reason": "invalid price precision" // 拒单原因 
      }
    ]
  }
}
```
