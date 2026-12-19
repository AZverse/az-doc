---
title: "撤销当前挂单"
sidebar_position: 9
sidebar_label: "撤销当前挂单"
---

<span class="api-method api-delete">DELETE</span>

<span class="api-path">`/spot/open-order`</span>

#### **限流规则**
10/s/apikey <br> 注意：参数以json形式放在body中

#### 请求参数

| 参数 | 类型 | 是否必须 | 默认值 | 描述 | 取值范围 |
| --- | --- | --- | --- | --- | --- |
| symbol | `string` | false |  | 交易对，不传代表所有 |  |
| bizType | `string` | false |  | 业务类型  SPOT-现货, PREDICTION-预测市场 |  |
| side | `string` | false |  | BUY-买,SELL-卖 |  |
| mode | `string` | false | CMD | 撤单模式：CMD-按指令批量撤销，ITERATOR-逐笔迭代撤销 |  |

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": {}   //ITERATOR 模式 result 为 true/false（是否有订单被撤销）；CMD 模式无数据
}
```
