---
title: "Get history records of deposit"
sidebar_position: 3
sidebar_label: "Get history records of deposit"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/deposit/history`</span>

#### Parameters

| Parameter | Type | Mandatory | Default | Description | Ranges |
| --- | --- | --- | --- | --- | --- |
| currency | `string` | false |  | Currency name, can be obtained from the response of "Get the supported currencies for deposit or withdrawal" API |  |
| chain | `string` | false |  | Transfer networks, can be obtained from the response of "Get the supported currencies for deposit or withdrawal" API |  |
| status | `string` | false |  | The <a href="../documentation/publicModule#depositWithdrawStatus">status</a> of deposit | SUBMIT、REVIEW、AUDITED、AUDITED_AGAIN、PENDING、SUCCESS、FAIL、CANCEL |
| fromId | `long` | false |  | Start ID, e.g. 6216559590087220004 |  |
| direction | `string` | false | NEXT | query direction | query direction:PREV, NEXT |
| limit | `int` | false | 10 | Limit number, max 200 | 1<=limit<=200 |
| startTime | `long` | false |  | Start time used for filtering deposit list, timestamp in milliseconds |  |
| endTime | `long` | false |  | End time used for filtering deposit list, timestamp in milliseconds |  |
| transactionId | `string` | false |  | Transaction hash, exact match. Can be combined with other filters |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {
    "hasPrev": true,            //Is there a previous page
    "hasNext": true,            //Is there a next page
    "items": [
      {
         "id": 169669597,       //Unique ID of the deposit record
         "currency": "xlm2",    //Currency name
         "chain": "XLM",        //Transfer Network
         "memo": "441824256",   //memo
         "toAccount": "SPOT",   //Account credited, e.g. SPOT, FUTURES
         "swapCurrency": "usdt",//Currency after swap (only when the deposited asset was auto-swapped, otherwise null)
         "swapAmount": "0.1",   //Amount after swap, string type (null when no swap)
         "swapPrice": "1",      //Swap price, string type (null when no swap)
         "status": "SUCCESS",   //The status of deposit
         "amount": "0.1",       //Deposit amount
         "confirmations": 12,   //Number of block confirmations
         "transactionId": "28dd15b5c119e00886517f129e5e1f8283f0286b277bcd3cd1f95f7fd4a1f7fc",   //Unique ID of transaction
         "address": "GBY6UIYEYLAAXRQXVO7X5I4BSSCS54EAHTUILXWMW6ONPM3PNEA3LWEC",     //Target address of deposit
         "fromAddr": "GBTISB3JK65DG6LEEYYFW33RMMDHBQ65AEUPE5VDBTCLYYFS533FTG6Q",    //From address of deposit
         "createdTime": 1667260957000   //Time of deposit record in millisecondstime
      }
    ]
  }
}
```
