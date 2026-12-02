---
title: "Basic Information of the Interface"
sidebar_position: 2
sidebar_label: "Basic Information of the Interface"
---

Due to the reasons of high latency and poor stability, it is not recommend to access the AZ API through a proxy.

GET request parameters are put in query Params, POST request parameters are put in request body.

Set the request header Content-Type to `application/json` (recommended) or `application/x-www-form-urlencoded`. In both cases the body is signed exactly as sent — see [Obtain Signature](./signSteps.md). `multipart/form-data` is not supported.

In addition to the parameters required by the interface itself, the signature must be passed in the request header `validate-signature` (not in the query Params or request body). The interface that does not need to pass the signature parameter will be additionally explained.
