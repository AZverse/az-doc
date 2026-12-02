---
title: "Heartbeat"
sidebar_position: 5
sidebar_label: "Heartbeat"
---

The client sends a heartbeat periodically (recommended every <= 30s); the connection is disconnected on idle timeout. Two forms are accepted:

* Text `ping` (case-insensitive) -> text `pong`.
* JSON `{"method":"ping"}` -> `{"pong":<ts>}` where `ts` is the server epoch millisecond timestamp.

**ping (text)**

```text
ping
```

**pong (text)**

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
