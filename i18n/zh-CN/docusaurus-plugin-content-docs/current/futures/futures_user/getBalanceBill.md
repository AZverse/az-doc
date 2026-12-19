---
title: "获取用户账务流水"
sidebar_position: 5
sidebar_label: "获取用户账务流水"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/balance/bills`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对 |  |
| coin | `string` | false | N/A | 币种 |  |
| type | `string` | false | N/A | 账单类型（枚举名，如 FEE、FUND、CLOSE_POSITION，取值见响应中的 type 字段） |  |
| direction | `string` | false | NEXT | 方向（PREV:上一页；NEXT:下一页） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | 条数 | 1~50，最大 50 |
| startTime | `integer` | false | N/A | 起始时间 |  |
| endTime | `integer` | false | N/A | 结束时间 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "hasNext": false, //是否有下一页
    "hasPrev": false, //是否有上一页
    "items": [ //数据列表
      {
        "afterAmount": 0, //变动后余额
        "amount": 0, //数量
        "coin": "", //币种
        "createdTime": 0, //时间
        "id": 0, //id
        "side": "", //ADD:划入;SUB:转出
        "accountId": 0, //账户id
        "bonus": 0, //体验金数量
        "bonusDisRate": 0, //体验金抵扣比例
        "equityBonus": "0", //本笔账单权益金变动额（带符号，0 表示无）
        "voucherId": 0, //体验券 id（非体验券账单为 null）
        "grantId": "0", //体验金发放 id（非体验金账单为 null）
        "bonusAllocations": [{"grantId": "0", "amount": "0"}], //体验金分摊明细
        "positionType": "", //仓位类型：CROSSED;ISOLATED
        "symbol": "", //交易对
        "type": "" //EXCHANGE:划转;CLOSE_POSITION:平仓盈亏;TAKE_OVER:仓位接管;QIANG_PING_MANAGER:强平管理费（手续费）;FUND:资金费用;FEE:手续费 (开仓、平仓、强平);ADL:自动减仓;TAKE_OVER:仓位接管MERGE:仓位合并
      }
    ]
  },
  "returnCode": 0
}
```
