---
title: "基本信息"
sidebar_position: 1
sidebar_label: "基本信息"
---

#### **基地址**

**生产环境: wss://f-ws.azverse.net/ws/account/futures**

**生产环境: wss://f-ws.azverse.xyz/ws/account/futures**

**测试环境: wss://f-ws.az-qa.xyz/ws/account/futures**


---


#### **Request Headers**

请求头必须添加压缩扩展协议。

<font color="#aa5500">Sec-Websocket-Extensions:permessage-deflate</font>


---


#### **协议**

* **鉴权在握手阶段完成（fail-closed）。** 在 WebSocket 升级请求上携带有效且未过期的登录 token，三选一：query（`?token=<token>` 或 `?zToken=<token>`）、cookie（`token` / `zToken`）、或 `Authorization: Bearer <token>` 头。若 token 缺失 / 无效 / 过期，服务端以 **HTTP 401** 拒绝握手并关闭连接（不返回任何 in-band 错误帧）。
* **API Key 用户获取 token：** 调用现货接口 [`POST /spot/ws-token`](../../spot/websocket_private/getToken.md)（按现货签名规则签名），返回的 token 可直接用于合约私有 WebSocket 握手。

* 用纯频道名订阅（无 `@listenKey` 后缀）：`{"method":"SUBSCRIBE","params":["order"],"id":"test1"}`；应答为 `{"id":"test1","code":200,"msg":"success"}`。

* 推送帧为扁平结构，携带 `ch`（频道名）、`data`（数据）与服务端毫秒时间戳 `ts`：`{"ch":"order","data":{...},"ts":1731231231000}`。

* 心跳为纯文本 `ping` -> `pong`；空闲 60s（无入站帧）后断开连接。

* 订阅成功后会推送用户相关数据。
