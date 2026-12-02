---
title: "委託單筆獲取"
sidebar_position: 16
sidebar_label: "委託單筆獲取"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/entrust-order/{entrustOrderId}`</span>

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| entrustOrderId | `number` | true |  | 委託訂單ID |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "id": "6216559590087220004",            //委託訂單ID
    "clientOrderId": "16559590087220001",   //客戶端訂單號
    "accountId": 123456,                    //賬戶ID
    "userId": "123456",                     //用戶ID
    "symbolId": 1001,                       //交易對ID
    "symbol": "BTC_USDT",                   //交易對名稱
    "side": "1",                            //訂單方向 [1=買(BUY);2=賣(SELL)]
    "type": "3",                            //訂單類型 [3=ENTRUST_PROFIT(止盈止損);4=ENTRUST_TRACK(跟蹤委託)]
    "timeInForce": "1",                     //有效方式 [1=GTC;2=FOK;3=IOC;4=GTX;5=GTX_SELF_CANCEL]
    "bizType": "1",                         //業務類型 [1=現貨(SPOT)]
    "price": "40000",                       //委託價格，止盈止損使用
    "quantity": "2",                        //數量
    "quoteQty": "48000",                    //金額，跟蹤委託買入時輸入
    "triggerPrice": "41000",                //觸發價格
    "currentPrice": "40500",                //當前價格
    "activePrice": "40000",                 //激活價格，跟蹤委託使用（非必填）
    "turnRate": "2",                        //回調幅度，跟蹤委託使用
    "priceDiff": "2",                       //價距，跟蹤委託使用
    "extremePrice": "40000",                //下單以來最高/最低價格（跟蹤委託）：買入記錄最低價，賣出記錄最高價
    "closed": false,                        //是否關閉
    "closedTime": 1655971400834,            //關閉時間
    "state": "1",                           //訂單狀態 [1=新建(NEW);2=已觸發(TRIGGERED);3=已過期(EXPIRED);4=已撤銷(CANCELED)]
    "activeState": "0",                     //跟蹤委託激活狀態 [0=INACTIVE(未激活);1=ACTIVE(已激活)]
    "triggerTime": 0,                       //觸發限價單或市價單時間
    "triggerState": "0",                    //下限價單或市價單結果 [0=NEW(新建);1=SUCCESS(成功);2=FAILED(失敗)]
    "rejectReason": "string",               //下單限價單或市價單失敗原因
    "ip": "127.0.0.1",                      //ip地址
    "createdTime": 1655958915583,           //創建時間
    "updatedTime": 1655958915583            //更新時間
  }
}
```
