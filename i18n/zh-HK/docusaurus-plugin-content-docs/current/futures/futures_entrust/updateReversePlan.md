---
title: "修改計劃反手"
sidebar_position: 22
sidebar_label: "修改計劃反手"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/az/future/trade/v1/entrust/update-reverse-plan`</span>

#### **限流規則**

200/s/apikey

#### 請求參數

| 參數 | 類型 | 是否必須 | 默認值 | 描述 | 取值範圍 |
| --- | --- | --- | --- | --- | --- |
| entrustId | `integer` | true | N/A | 計劃反手id |  |
| triggerPriceType | `string` | true | N/A | 觸發價格類型：INDEX_PRICE(指數價格)；MARK_PRICE(標記價格)；LATEST_PRICE(最新價格) | INDEX_PRICE;MARK_PRICE;LATEST_PRICE |
| stopPrice | `number` | true | N/A | 觸發價格 |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": {},
  "returnCode": 0
}
```
