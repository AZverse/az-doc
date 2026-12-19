---
title: "下單"
sidebar_position: 1
sidebar_label: "下單"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/trade/v1/order/create`</span>

#### **OrigQty 計算公式**

###### **公式**  

 origQty = (Balance * Percent * Leverage ) / Mark_price

###### **解釋**

    Balance : (walletBalance - openOrderMarginFrozen) , api: /future/user/v1/compat/balance/list  

    Percent : 用戶輸入 , 例如: 0.2 

    Leverage : 槓桿倍數 , 例如: 20 

    Mark_price : 市場標記價格 , 例如: 88888 (btc_usdt) 

    baseCoinPrecision : origQty（幣量）保留的小數精度 , api: /future/market/v1/public/symbol/detail  

###### **舉例**
 10000 * 0.2 * 20 / 88888 = 0.45 (按 baseCoinPrecision 保留精度)

#### **限流規則**
200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| clientOrderId | `string` | false | N/A | 自定義訂單id |  |
| symbol | `string` | true |  | 交易對 |  |
| orderSide | `string` | true | N/A | 買賣方向：BUY;SELL | BUY;SELL |
| orderType | `string` | true | N/A | 訂單類型：LIMIT；MARKET | LIMIT；MARKET |
| origQty | `number` | true | N/A | 數量（幣） |  |
| price | `number` | false | N/A | 價格 |  |
| timeInForce | `string` | false | GTC | 有效方式：GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL | GTC;IOC;FOK;GTX;RPI;GTX_SELF_CANCEL |
| triggerProfitPrice | `number` | false | N/A | 止盈價 |  |
| triggerStopPrice | `number` | false | N/A | 止損價 |  |
| positionSide | `string` | false | N/A | 倉位方向：LONG;SHORT（單向持倉賬戶可不傳） | LONG;SHORT |
| reduceOnly | `boolean` | false | false | 只減倉 |  |
| stp | `boolean` | false | false | 自成交防護：true 禁止自成交；false 允許自成交 |  |
| marketOrderLevel | `integer` | false | N/A | 市價最優檔：1 為對手價；5、10、15 為對應檔位 |  |
| triggerPriceType | `string` | false | N/A | 止盈止損觸發價格類型 | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| profitDelegateOrderType | `string` | false | N/A | 止盈委託訂單類型 | LIMIT;MARKET |
| profitDelegateTimeInForce | `string` | false | N/A | 止盈委託有效方式 | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| profitDelegatePrice | `number` | false | N/A | 止盈委託價格 |  |
| stopDelegateOrderType | `string` | false | N/A | 止損委託訂單類型 | LIMIT;MARKET |
| stopDelegateTimeInForce | `string` | false | N/A | 止損委託有效方式 | GTC;IOC;FOK;GTX;GTX_SELF_CANCEL |
| stopDelegatePrice | `number` | false | N/A | 止損委託價格 |  |
| leverage | `integer` | false | N/A | 槓桿倍數 |  |
| marginCoin | `string` | false | Quote coin | 保證金幣種，如 USDT/USDC/USDS；不傳則默認為交易對的計價幣 |  |
| newOrderRespType | `string` | false | ACK | 響應類型：ACK 受理即返回訂單id；RESULT 對市價單及 IOC/FOK 限價單最多等待 1 秒，返回訂單終態（見下方說明） | ACK;RESULT |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "result": "554845056780618880",  //訂單id
  "returnCode": 0
}
```

#### **newOrderRespType=RESULT 說明**

- 不傳或傳 `ACK`：與原有行為一致，`result` 為訂單id字符串。
- 傳 `RESULT`：受理成功後 `result` 為訂單對象（見 Response (RESULT)）。市價單及 `timeInForce` 為 `IOC` / `FOK` 的限價單最多再等待 1 秒，返回訂單終態；其他訂單（如 GTC）立即返回，`state` 為 `NEW`。
- `state` 為 `FILLED` / `CANCELED` / `REJECTED`：已是終態，`executedQty`（成交數量）/ `avgPrice`（成交均價）/ `cumQuote`（成交金額）為最終值；`CANCELED` 時返回 `cancelReason`，如 `IOC_REMAINDER`（IOC 未成交部分被撤）、`FOK_NOT_FILLABLE`（FOK 無法全部成交被撤）。
- `state` 為 `NEW`：1 秒內未拿到終態，請通過 WS 訂單推送或查單接口獲取最終狀態。
- 與幣安的差異：IOC/FOK 未成交部分為 `CANCELED` + `cancelReason`（幣安為 `EXPIRED`）；不支持 `FULL`。
- 其他取值返回錯誤碼 `invalid_params`；下單被拒時返回與不傳該參數相同。
- 使用 `clientOrderId` 重試時請保持參數一致：重複提交返回首單當前狀態（`duplicate: true`），不會再次等待。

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
    "cumQuote": "444.2561",  //CANCELED 時另返回 cancelReason，空字段不返回
    "marginFrozen": "0",
    "ts": 1797468950334,
    "duplicate": false
  },
  "returnCode": 0
}
```
