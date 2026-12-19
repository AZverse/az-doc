---
title: "下单"
sidebar_position: 1
sidebar_label: "下单"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/order/create`</span>

#### **OrigQty 计算公式**

###### **公式**  

 origQty = (Balance * Percent * Leverage ) / Mark_price

###### **解释**

    Balance : (walletBalance - openOrderMarginFrozen) , api: /future/user/v1/compat/balance/list  

    Percent : 用户输入 , 例如: 0.2 

    Leverage : 杠杆倍数 , 例如: 20 

    Mark_price : 市场标记价格 , 例如: 88888 (btc_usdt) 

    baseCoinPrecision : origQty（币量）保留的小数精度 , api: /future/market/v1/public/symbol/detail  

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
| positionSide | `string` | false | N/A | 仓位方向：LONG;SHORT（单向持仓账户可不传） | LONG;SHORT |
| reduceOnly | `boolean` | false | false | 只减仓 |  |
| stp | `boolean` | false | false | 自成交防护：true 禁止自成交；false 允许自成交 |  |
| marketOrderLevel | `integer` | false | N/A | 市价最优档：1 为对手价；5、10、15 为对应档位 |  |
| triggerPriceType | `string` | false | N/A | 止盈止损触发价格类型 | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| profitDelegateOrderType | `string` | false | N/A | 止盈委托订单类型 | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | 止盈委托有效方式 | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | 止盈委托价格 |  |
| stopDelegateOrderType | `string` | false | N/A | 止损委托订单类型 | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | 止损委托有效方式 | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | 止损委托价格 |  |
| leverage | `integer` | false | N/A | 杠杆倍数 |  |
| marginCoin | `string` | false | Quote coin | 保证金币种，如 USDT/USDC/USDS；不传则默认为交易对的计价币 |  |
| newOrderRespType | `string` | false | ACK | 响应类型：ACK 受理即返回订单id；RESULT 对市价单及 IOC/FOK 限价单最多等待 1 秒，返回订单终态（见下方说明） | ACK;RESULT |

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

#### **newOrderRespType=RESULT 说明**

- 不传或传 `ACK`：与原有行为一致，`result` 为订单id字符串。
- 传 `RESULT`：受理成功后 `result` 为订单对象（见 Response (RESULT)）。市价单及 `timeInForce` 为 `IOC` / `FOK` 的限价单最多再等待 1 秒，返回订单终态；其他订单（如 GTC）立即返回，`state` 为 `NEW`。
- `state` 为 `FILLED` / `CANCELED` / `REJECTED`：已是终态，`executedQty`（成交数量）/ `avgPrice`（成交均价）/ `cumQuote`（成交金额）为最终值；`CANCELED` 时返回 `cancelReason`，如 `IOC_REMAINDER`（IOC 未成交部分被撤）、`FOK_NOT_FILLABLE`（FOK 无法全部成交被撤）。
- `state` 为 `NEW`：1 秒内未拿到终态，请通过 WS 订单推送或查单接口获取最终状态。
- 与币安的差异：IOC/FOK 未成交部分为 `CANCELED` + `cancelReason`（币安为 `EXPIRED`）；不支持 `FULL`。
- 其他取值返回错误码 `invalid_params`；下单被拒时返回与不传该参数相同。
- 使用 `clientOrderId` 重试时请保持参数一致：重复提交返回首单当前状态（`duplicate: true`），不会再次等待。

**Response (RESULT)**

```json
{
  "error": null,
  "msgInfo": "success",
  "result": {
    "orderId": "703665590157735680",
    "state": "FILLED",  //NEW;FILLED;CANCELED;REJECTED
    "symbol": "btc_usdt",
    "orderSide": "BUY",
    "positionSide": "LONG",
    "orderType": "MARKET",
    "origQty": "0.01",
    "executedQty": "0.01",
    "avgPrice": "44425.61",
    "cumQuote": "444.2561",  //CANCELED 时另返回 cancelReason，空字段不返回
    "marginFrozen": "0",
    "ts": 1797468950334,
    "duplicate": false
  },
  "returnCode": 0
}
```
