---
title: "获取所有交易对的指数价格"
sidebar_position: 12
sidebar_label: "获取所有交易对的指数价格"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/future/market/v1/public/q/index-price`</span>

注：**此方法不需要签名**

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false | N/A | 交易对；传入时仅返回该交易对（单元素数组） |  |

**Response**

```json
{
  "error": {
    "code": "",
    "msg": ""
  },
  "msgInfo": "success",
  "returnCode": 0,
  "result": [
    {
        "s": "eth_usdt",   //交易对
        "p": "3857.579503",//价格
        "t": 1761980457446 //时间
    }
  ]
}
```
