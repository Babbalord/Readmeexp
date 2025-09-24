---
title: SUBCRIBE Orders
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Returns order status if any changes occur.
  </span>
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
    "1-0": "**data** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name: `orders`"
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
	"data": ["orders"]
}
```

<br>

<span class="ws-small-font">**RESPONSE**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**channel** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name: `orders`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nUpdate timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**orders** <span class=\"ws-data-type ws-small-font\">array of objects</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder updates in `Order` object format.  \n<div style=\"height: 10px\"></div><table><tr><td class=\"child-header\">**ORDER OBJECT**</td></tr><tr><td>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder ID. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`</td></tr><tr><td>**account** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAccount's Ethereum address. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`</td></tr><tr><td>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12` </td></tr><tr><td>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument name. Eg. `ETH-24DEC22-1250-C`</td></tr><tr><td>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of instrument. Allowed values: `OPTION` `PERPETUAL`</td></tr><tr><td>**order_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder type. Allowed values: `limit` `market`</td></tr><tr><td>**side** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrade side. Allowed values: `buy` `sell`</td></tr><tr><td>**price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nPrice in USD. Eg. `12.23`</td></tr><tr><td>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount of contracts. Eg. `12.23`</td></tr><tr><td>**filled** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount filled. Eg. `10.4`</td></tr><tr><td>**order_status** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder status. Allowed values: `opened` `cancelled` `partial` `filled`</td></tr><tr><td>**created_timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nCreated timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`</td></tr><tr><td>**system_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder's system type. Eg. `WEB` or `API`</td></tr></table>"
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
	"channel": "orders",
	"data": {
		"timestamp": "1673671845685460000",
		"orders": [
			{
				"order_id": "0xbc39f8c0dd85c0f7059124b2d2c6c2ec87f4a0e748ae21c66e98fbfa1974981e",
				"account": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
				"instrument_id": "8",
				"instrument_name": "ETH-14JAN23-1500-P",
				"instrument_type": "OPTION",
				"order_type": "limit",
				"side": "sell",
				"price": "1200",
				"amount": "2",
				"filled": "0",
				"order_status": "opened",
				"created_timestamp": 1673671845684502000
			}
		]
	}
}

```

<br>