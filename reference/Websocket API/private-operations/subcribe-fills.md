---
title: SUBCRIBE Fills
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Returns fills when orders are filled. </span>
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<span class="ws-small-font">**REQUEST**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code allowed values: `subscribe` `unsubscribe`",
    "1-0": "**data** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name: `fills`"
  },
  "cols": 1,
  "rows": 2,
  "align": [
    "left"
  ]
}
[/block]


<details>
<summary>Example</summary>

```json
{
	"op":"subscribe", 
	"data": ["fills"]
}
```

</details>
<br>

<span class="ws-small-font">**RESPONSE**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**channel** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name: `fills`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nUpdate timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**fill** <span class=\"ws-data-type ws-small-font\">object</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nFill updates in `Fill` object format.  \n<div style=\"height: 10px\"></div><table><tr><td class=\"child-header\">**FILL OBJECT**</td></tr>  \n<tr><td>**trade_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nUnique ID of the trade. If the subscribed account is the taker, this is the same as taker_trade_id. Eg. `DwmDn5XnEyiqx5AB5CM4W8bgD137ASX4Lz1XWBYqvpX2`</td></tr>  \n<tr><td>**taker_trade_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nUnique ID of the taker trade. Eg. `DwmDn5XnEyiqx5AB5CM4W8bgD137ASX4Lz1XWBYqvpX2`</td></tr>  \n<tr><td>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder ID. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`</td></tr><tr><td>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12` </td></tr><tr><td>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument name. Eg. `ETH-24DEC22-1250-C`</td></tr><tr><td>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of instrument. Allowed values: `OPTION` `PERPETUAL`</td></tr><tr><td>**price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nPrice in USD. Eg. `12.23`</td></tr><tr><td>**side** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrade side. Allowed values: `buy` `sell`</td></tr><tr><td>**fees** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nFees in USD. Eg. `12.23`</td></tr><tr><td>**filled** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount filled. Eg. `10.4`</td></tr><tr><td>**order_status** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder status. Allowed values: `partial` `filled`</td></tr><tr><td>**liquidity** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nLiquidity side. Allowed values: `taker` `maker`</td></tr><tr><td>**created_timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nCreated timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`</td></tr>  \n<tr><td>**system_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nSystem type for the order. Allowed values: `API` `WEB`<tr></td></tr></table>"
  },
  "cols": 1,
  "rows": 3,
  "align": [
    "left"
  ]
}
[/block]


<details>
<summary>Example</summary>

```json
{
	"channel": "fills",
	"data": {
		"timestamp": "1673671845685460000",
		"fill": {
				"trade_id": "DwmDn5XnEyiqx5AB5CM4W8bgD137ASX4Lz1XWBYqvpX2",
      	"taker_trade_id": "DwmDn5XnEyiqx5AB5CM4W8bgD137ASX4Lz1XWBYqvpX2",
				"order_id": "0xbc39f8c0dd85c0f7059124b2d2c6c2ec87f4a0e748ae21c66e98fbfa1974981e",
				"instrument_id": "8",
				"instrument_name": "ETH-14JAN23-1500-P",
				"instrument_type": "OPTION",
				"price": "12.23",
				"side": "sell",
				"fees": "0.23",	
				"filled": "3",
				"order_status": "partial",
				"liquidity": "taker",
				"created_timestamp": "1673671845684502000",
      	"system_type": "API"
		}
	}
}

```

</details>
<br>