---
title: "心跳"
sidebar_position: 5
sidebar_label: "心跳"
---

客戶端定期發送心跳（建議每 <= 30s 一次），空閒超時斷連。接受兩種形式：

* 文本 `ping`（大小寫不敏感）-> 文本 `pong`。

* JSON `{"method":"ping"}` -> `{"pong":<ts>}`，其中 `ts` 爲服務端毫秒時間戳。

**ping (文本)**

```text
ping
```

**pong (文本)**

```text
pong
```

**ping (JSON)**

```javascript
{"method":"ping"}
```

**pong (JSON)**

```json
{"pong": 1661856036925}
```
