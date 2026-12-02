---
title: "接口的基本信息"
sidebar_position: 2
sidebar_label: "接口的基本信息"
---

鉴于延迟高和稳定性差等原因，不建议通过代理的方式访问API。

GET请求参数放入query Params中，POST请求参数放入request body中

请求头信息请设置为：Content-Type=application/json

对于/public以外开头的请求，需要对请求报文进行签名
