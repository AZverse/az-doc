---
title: "Subscription parameters"
sidebar_position: 6
sidebar_label: "Subscription parameters"
---

**format**

A plain channel name, one of:

`order` , `trade` , `balance` , `position` , `notify` , `entrust` , `profit` , `track_entrust` , `user_profile` , `plan_reverse_entrust` .

There is no `@listenKey` (or any other) suffix — the account is bound from the login token at handshake time.
