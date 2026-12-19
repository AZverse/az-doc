---
title: "一键平仓"
sidebar_position: 12
sidebar_label: "一键平仓"
---

<span class="api-method api-post">POST</span>

<span class="api-path">`/future/user/v1/position/close-all`</span>

#### **限流规则**

200/s/apikey

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对（不传时平掉所有交易对的持仓） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "",
  "result": true,
  "returnCode": 0
}
```

