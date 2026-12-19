---
title: "Get User's Account Flow Information"
sidebar_position: 5
sidebar_label: "Get User's Account Flow Information"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/user/v1/balance/bills`</span>

#### **Limit Flow Rules**

200/s/apikey

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | Trading pairs (queries all trading pairs if not passed) |  |
| coin | `string` | false | N/A | Currency |  |
| type | `string` | false | N/A | Bill type (enum name, e.g. FEE, FUND, CLOSE_POSITION; see the type field in the response) |  |
| direction | `string` | false | NEXT | Direction（PREV:Previous page；NEXT:Next page） | PREV;NEXT |
| id | `integer` | false | N/A | id |  |
| limit | `integer` | false | 10 | Limit | 1~50, max 50 |
| startTime | `integer` | false | N/A | Start time |  |
| endTime | `integer` | false | N/A | End time |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {
    "hasNext": false, //Is there a next page
    "hasPrev": false, //Is there a previous page
    "items": [ //Datasheets
      {
        "afterAmount": 0, //Balance after change
        "amount": 0, //Quantity
        "coin": "", //Currency
        "createdTime": 0, //Time
        "id": 0, //id
        "side": "", //ADD:transfer in;SUB:transfer out
        "accountId": 0, //Account id
        "bonus": 0, //Bonus (trial fund) amount
        "bonusDisRate": 0, //Bonus deduction rate
        "equityBonus": "0", //Equity bonus change of this bill (signed, 0 means none)
        "voucherId": 0, //Voucher id (null if not a voucher bill)
        "grantId": "0", //Bonus grant id (null if not a bonus bill)
        "bonusAllocations": [{"grantId": "0", "amount": "0"}], //Bonus allocation details
        "positionType": "", //Position type: CROSSED;ISOLATED
        "symbol": "", //Trading pair
        "type": "" //EXCHANGE:transfer;CLOSE_POSITION:Offset profit and loss;TAKE_OVER:position takeover;QIANG_PING_MANAGER:Liquidation management fee (fee);FUND:Fund Fee;FEE:Fee(Open position, liquidation, Forced liquidation);ADL:Adl;TAKE_OVER:position takeover;MERGE:Position Merge
      }
    ]
  },
  "returnCode": 0
}
```
