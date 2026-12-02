---
title: "批量下、撤單"
sidebar_position: 8
sidebar_label: "批量下、撤單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/order/batch`</span>

#### **備註**

僅供做市商使用

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| createOrderFirst | `bool` | false | true | 默認下單優先，否則撤單優先 |  |
| createOrders | `Set<OrderCreateDTO>` | false |  | 下單列表，下單參數OrderCreateDTO集合 | 最大支持100個 |
| cancelOrderIds | `Set<Long>` | false |  | 撤單列表，訂單Id的集合 | 最大支持100個 |

#### OrderCreateDTO

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `string` | true | N/A | 自定義訂單id |  |
| symbol | `string` | true |  | 交易對 |  |
| orderSide | `string` | true | N/A | 買賣方向：BUY;SELL | BUY;SELL |
| orderType | `string` | true | N/A | 訂單類型：LIMIT；MARKET | LIMIT；MARKET |
| origQty | `number` | true | N/A | 數量（幣） |  |
| price | `number` | false | N/A | 價格 |  |
| timeInForce | `string` | false | GTC | 有效方式：GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL | GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL |
| triggerProfitPrice | `number` | false | N/A | 止盈價 |  |
| triggerStopPrice | `number` | false | N/A | 止損價 |  |
| positionSide | `string` | true | N/A | 倉位方向：LONG;SHORT | LONG;SHORT |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": {
                "createOrdersResponse": [
                  {
                    "clientOrderId": "abc123",
                    "orderId": "100001",
                    "createState": 1
                  }
                ],
                "cancelOrdersResponse": [
                  {
                    "cancelOrderId": "100002",
                    "cancelState": 1
                  }
                ]      
   },
  "returnCode": 0
}
```
