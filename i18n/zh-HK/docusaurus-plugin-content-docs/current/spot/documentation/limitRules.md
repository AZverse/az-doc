---
title: "限頻規則"
sidebar_position: 3
sidebar_label: "限頻規則"
---

部分接口會有限流控制(對應接口下會有限流說明)，限流主要分爲網關限流和WAF限流。

若接口請求觸發了網關限流則會返回429，表示警告訪問頻次超限，即將被封IP或者apiKey。

網關限流分爲針對IP和apiKey限流。

IP限流示例說明：100/s/ip，表示每個IP每秒該接口請求次數限制。

apiKey限流示例說明：50/s/apiKey，表示每個apiKey每秒該接口請求次數限制。
