---
title: "獲取AZ可充提的幣種"
sidebar_position: 1
sidebar_label: "獲取AZ可充提的幣種"
---

<span class="api-method api-get">GET</span>

<span class="api-path">`/az/spot/public/wallet/support/currency`</span>

#### **備註**
currency  、chain 字段需要在後續充值/提現接口中使用

**Response**

```json
{
  "rc": 0,
  "mc": "string",
  "ma": [
    {}
  ],
  "result": [
    {
        "currency": "BTC",                       //幣種
        "supportChains": [
            {
                "chain": "Bitcoin",              //支持的轉賬網絡
                "depositEnabled": true,          //是否支持充值，true:支持，false:不支持
                "withdrawEnabled": true,         //是否支持提現，true:支持，false:不支持
                "contract": "contractaddress",   //合約地址
                "depositMinAmount": 0.0001,      //最小充值數量
                "depositFeeRate": 0,             //充值費率，恆爲 0（充值不收費）
                "depositConfirmations": 2,       //充值所需區塊確認數
                "withdrawMinAmount": 10,         //最小提現數量
                "withdrawPrecision": 8,          //提幣數量精度（小數位數）
                "withdrawFeeAmount": 0.2,        //提現手續費
                "withdrawFeeCurrency": "BTC",    //提現手續費幣種名稱
                "withdrawFeeCurrencyId": 1       //提現手續費幣種id
            }
        ]           
    },
    {
        "currency": "ETH",                       //幣種
        "supportChains": [
            {
                "chain": "Ethereum",             //支持的轉賬網絡
                "depositEnabled": true,          //是否支持充值，true:支持，false:不支持
                "withdrawEnabled": true,         //是否支持提現，true:支持，false:不支持
                "contract": "contractaddress",   //合約地址
                "depositMinAmount": 0.01,        //最小充值數量
                "depositFeeRate": 0,             //充值費率，恆爲 0（充值不收費）
                "depositConfirmations": 12,      //充值所需區塊確認數
                "withdrawMinAmount": 10,         //最小提現數量
                "withdrawPrecision": 8,          //提幣數量精度（小數位數）
                "withdrawFeeAmount": 0.2,        //提現手續費
                "withdrawFeeCurrency": "ETH",    //提現手續費幣種名稱
                "withdrawFeeCurrencyId": 2       //提現手續費幣種id
            }
        ]
    }
  ]
}
```
