---
title: "公共模塊"
sidebar_position: 10
sidebar_label: "公共模塊"
---

#### **Order Create State** {#createState}


  | State | Description |
  | --- | --- |
  | OK | Success |
  | PLATFORM_REJECT | 平臺拒單 |
  | INSUFFICIENT_BALANCE | 餘額不足 |
  | INSUFFICIENT_POSITION | 倉位不足 |
  | ORDER_NUMBER_LIMIT | 訂單數量已達上限 |
  | LEVERAGE_MAX_QUANTITY_LIMIT | 達到槓桿數量上限 |  
  | OPEN_ORDER_PRICE_LIMIT | 觸發開倉價格限制 |  
  | OPEN_ORDER_MIN_NOMINAL_VALUE_LIMIT | 觸發開倉名義價值最低限制 |
  | OPEN_ORDER_MAX_NOMINAL_VALUE_LIMIT | 觸發開倉名義價值最高限制 |
  | POSITION_TYPE_MISMATCH | 持倉類型不匹配 |
  | INSUFFICIENT_LEVELING_QUANTITY | 可用於平倉的數量不足 |
  | POSITION_ALREADY_LIQUIDATION | 倉位已被平倉 |
  | MARKET_DEVIATION_RISK_CONTROL | 市場偏離風險控制 |
  | OPEN_ORDER_BUY_PRICE_LIMIT | 買入價格不能超過P1（P1=標記價格 * (1 + 買單限制)） |
  | OPEN_ORDER_SELL_PRICE_LIMIT | 賣出價格不能低於P2（P2=標記價格 * (1 - 賣單限制)） |
  | RISK_USER_LIMIT_LEVERAGE | 風險用戶槓桿限制 |
  | EXIST_BONUS_POSITON_NOT_CREATE_REVERSE_POSITION | 由於存在贈金倉位，無法開立反向倉位 |
  | EXIST_DEPOSIT_COUPON_NOT_CREATE_ISOLATED_ORDER | 存在充值券時，無法創建逐倉訂單 |
  | MARKPRICE_INVALID | 標記價格無效，無法創建訂單 |


#### **Order Cancel State** {#cancelState}

  | State | Description |
  | --- | --- |
  | OK | Success |
  | ORDER_CANCELED | 無效訂單 |
  | PLATFORM_REJECT | 平臺拒單 |
