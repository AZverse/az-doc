---
title: "Push message format"
sidebar_position: 4
sidebar_label: "Push message format"
---

Push frames are flat and carry a `ch` field identifying the channel, the `data` payload, and a `ts` server timestamp (epoch millisecond). Field keys inside `data` are short keys.

**format**

```javascript
{
    "ch": "balance",   //channel
    "data": { },       //payload (short keys)
    "ts": 1656043204763
}
```
