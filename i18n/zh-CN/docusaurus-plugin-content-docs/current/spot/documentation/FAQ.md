---
title: "FAQ"
sidebar_position: 12
sidebar_label: "FAQ"
---

1.AUTH_105：服务器在校验请求头参数validate-timestamp(validTimeStamp)、validate-recvwindow（recvwindow）时，
需要满足以下规则：`|dealTimeStamp - validTimeStamp| < recvwindow`（dealTimeStamp 为请求被处理时的服务器时间，单位毫秒），否则就会返回AUTH_105，为了避免此错误，建议validate-timestamp 设置为请求发出的时间，以毫秒为单位，validate-recvwindow设置的大一点

2.AUTH_103（签名错误）：服务器计算签名所用的待签名串与你的不一致。请对照[签名生成](./signSteps.md)和[签名常见错误](./signErrors.md)逐项检查；其中的测试向量可用于离线验证你的代码。
