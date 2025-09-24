---
title: SUBCRIBE Trades
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Returns matched order details. </span>
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
<span class="ws-small-font">**REQUEST**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code allowed values: `subscribe` `unsubscribe`",
    "1-0": "**data** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name in the format `trades:ASSET` or `trades:INSTRUMENT_NAME`. Eg. `trades:ETH` or `trades:ETH-31MAR23-1350-C`"
  },
  "cols": 1,
  "rows": 2,
  "align": [
    "left"
  ]
}
[/block]

- `ASSET` allowed values: `ETH`

<details>
<summary>Example</summary>

```json
{
	"op":"subscribe", 
	"data": ["trades:ETH-31MAR23-1350-C"]
}
```



</details>
<br>

<span class="ws-small-font">**RESPONSE**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**channel** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name in the format `index:ASSET`. Eg. `index:ETH`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**trade_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrade transaction hash. Eg. `0x17897e438f15c459a3a4ed44687dc7f0c4c678b2b005ea87bbae35346f279f02`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument name. Eg.` ETH-24DEC22-1250-C`",
    "4-0": "<span class=\"ws-small-font\">data.</span>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of instrument. Allowed values: `OPTION` `PERPETUAL`",
    "5-0": "<span class=\"ws-small-font\">data.</span>**side** <span class=\"ws-data-type ws-small-font\">object</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrade side. Allowed values: `buy` `sell`",
    "6-0": "<span class=\"ws-small-font\">data.</span>**price** <span class=\"ws-data-type ws-small-font\">object</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nPrice in USD. Eg. `12.23`",
    "7-0": "<span class=\"ws-small-font\">data.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span>  \nAmount of contracts. Eg. `10.4`",
    "8-0": "<span class=\"ws-small-font\">data.</span>**created_timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTimestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`"
  },
  "cols": 1,
  "rows": 9,
  "align": [
    "left"
  ]
}
[/block]

<details>
<summary>Example</summary>

```json
{
    "channel": "trades:ETH-20JAN23-1200-P",
    "data": {
        "trade_id": "0x17897e438f15c459a3a4ed44687dc7f0c4c678b2b005ea87bbae35346f279f02",
        "instrument_id": 830,
        "instrument_name": "ETH-20JAN23-1200-P",
        "instrument_type": "OPTION",
        "side": "sell",
        "price": "0.58",
        "amount": "1",
        "created_ttimestamp": "1674118637229190091",
    }
}

```



</details>
<br>