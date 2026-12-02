---
title: "公共模塊"
sidebar_position: 10
sidebar_label: "公共模塊"
---

#### **訂單狀態碼及含義** {#orderStatusCn}


  | State | 說明 |
  | --- | --- |
  | NEW | 新建 |
  | PARTIALLY_FILLED | 部分成交 |
  | FILLED | 全部成交 |
  | CANCELED | 用戶撤單 |
  | REJECTED | 下單失敗 |
  | EXPIRED | 過期(time_in_force撤單或溢價撤單) |

#### **訂單類型及含義** {#orderTypeCn}

  | Type | 說明 |
  | --- | --- |
  | LIMIT | 限價單 |
  | MARKET | 市價單 |

#### **交易對狀態及含義** {#symbolStatuCn}

  | State | 說明 |
  | --- | --- |
  | ONLINE | 上線的 |
  | OFFLINE | 下線的 |
  | DELISTED | 退市的 |

#### **有效方式及含義** {#timeInForcesCn}
  這裏定義了訂單多久能夠失效

  | TimeInForces | 說明 |
  | --- | --- |
  | GTC | 成交爲止,一直有效 |
  | IOC | 無法立即成交(喫單)的部分就撤銷 |
  | FOK | 無法全部立即成交就撤銷 |
  | GTX | 只掛單，觸發成交條件會被立即撤銷 |

#### **充值/提現記錄狀態碼及含義** {#depositWithdrawStatusCn}


  | Status | 說明 |
  | --- | --- |
  | SUBMIT | 提現: 未凍結 |
  | REVIEW | 提現: 已凍結,待審覈 |
  | AUDITED | 提現: 已審覈,發送錢包,待上鍊 |
  | AUDITED_AGAIN | 複審中 |
  | PENDING | 充值/提現: 已上鍊 |
  | SUCCESS | 完成 |
  | FAIL | 失敗 |
  | CANCEL | 已取消 |

#### **BizType** {#bizTypeCn}


  | Status | Description |
  | --- | --- |
  | SPOT | 現貨 |
  | FUTURES_U | 合約u本位  |
