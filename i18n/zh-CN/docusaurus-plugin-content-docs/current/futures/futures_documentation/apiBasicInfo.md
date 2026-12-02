---
title: "接口的基本信息"
sidebar_position: 2
sidebar_label: "接口的基本信息"
---

鉴于延迟高和稳定性差等原因，不建议通过代理的方式访问API。

GET请求参数放入query Params中，POST请求参数放入request body中

请求头 Content-Type 请设置为 `application/json`（推荐）或 `application/x-www-form-urlencoded`。两种情况下，请求体都按实际发送的原样参与签名，详见[签名生成](./signSteps.md)。不支持 `multipart/form-data`。

除了接口本身所需的参数外，签名 signature 需通过请求头 `validate-signature` 传递（不放在 query Params 或 request body 中）， 不需要传递签名参数的接口会额外说明。
