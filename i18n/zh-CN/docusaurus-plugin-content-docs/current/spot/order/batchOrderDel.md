---
title: "批量撤单"
sidebar_position: 7
sidebar_label: "批量撤单"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/spot/batch-order`</span>

注意：参数以json形式放在body中

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| clientBatchId | `string` | false |  | 客户端批次号 |  |
| orderIds | `array` | true |  | 1-300 个订单ID，例：6216559590087220004,6216559590087220005 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {}
}
```
