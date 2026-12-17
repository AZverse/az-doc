---
title: "充值历史"
sidebar_position: 3
sidebar_label: "充值历史"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/deposit/history`</span>

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| currency | `string` | false |  | 币种名称，可从“获取AZ可充提的币种”接口中获取 |  |
| chain | `string` | false |  | 转账网络名称，可从“获取AZ可充提的币种”接口中获取 |  |
| status | `string` | false |  | 充值记录的<a href="../documentation/publicModule#depositWithdrawStatusCn">状态</a> | SUBMIT、REVIEW、AUDITED、AUDITED_AGAIN、PENDING、SUCCESS、FAIL、CANCEL |
| fromId | `long` | false |  | 上次开始分页的Id，即记录的主键id |  |
| direction | `string` | false | NEXT | 分页方向 | NEXT：下一页，PREV：上一页 |
| limit | `int` | false | 10 | 每页记录数，最大不超过200 | 1<=limit<=200 |
| startTime | `long` | false |  | 查询范围开始边界，毫秒级时间戳 |  |
| endTime | `long` | false |  | 查询范围结束边界，毫秒级时间戳 |  |
| transactionId | `string` | false |  | 交易哈希，精确匹配；可与其他筛选条件同时使用 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,            //是否有上一页
    "hasNext": true,            //是否有下一页
    "items": [
      {
         "id": 169669597,       //提现记录id
         "currency": "xlm2",    //币种名称
         "chain": "XLM",        //转账网络名称
         "memo": "441824256",   //memo
         "toAccount": "SPOT",   //入账账户，例如 SPOT、FUTURES
         "swapCurrency": "usdt",//互换后币种（仅当充值资产被自动互换时返回，否则为 null）
         "swapAmount": "0.1",   //互换后数量，字符串类型（无互换时为 null）
         "swapPrice": "1",      //互换价格，字符串类型（无互换时为 null）
         "status": "SUCCESS",   //充值状态
         "amount": "0.1",       //充值金额
         "confirmations": 12,   //区块确认数
         "transactionId": "28dd15b5c119e00886517f129e5e1f8283f0286b277bcd3cd1f95f7fd4a1f7fc",   //交易哈希
         "address": "GBY6UIYEYLAAXRQXVO7X5I4BSSCS54EAHTUILXWMW6ONPM3PNEA3LWEC",     //充值目标地址
         "fromAddr": "GBTISB3JK65DG6LEEYYFW33RMMDHBQ65AEUPE5VDBTCLYYFS533FTG6Q",    //来源地址
         "createdTime": 1667260957000   //充值时间，毫秒级时间戳
      }
    ]
  }
}
```
