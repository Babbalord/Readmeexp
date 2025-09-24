---
title: SUBCRIBE Positions
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Returns relevant positions if any changes occur.
  </span>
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
    "1-0": "**data** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>\nChannel name: `positions`",
    "0-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>\nOperation code allowed values: `subscribe` `unsubscribe`"
  },
  "cols": 1,
  "rows": 2
}
[/block]
<details>
<summary>Example</summary>

```json
{
	"op":"subscribe", 
	"data": ["positions"]
}
```

</details>
<br>

<span class="ws-small-font">**RESPONSE**</span>
[block:parameters]
{
  "data": {
    "0-0": "**channel** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>\nChannel name: `positions`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nUpdate timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**positions** <span class=\"ws-data-type ws-small-font\">array of objects</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nPositions in `Position` object format.\n<div style=\"height: 10px\"></div><table><tr><td style=\"background-color: white\">**POSITION OBJECT**</td></tr><tr><td>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nInstrument ID number. Eg. `12` </td></tr><tr><td>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nInstrument name. Eg. `ETH-24DEC22-1250-C`</td></tr><tr><td>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nAmount of contracts. Negative amount means the position is net short. Eg. `12.23`</td></tr><tr><td>**mark_price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nMark price. Eg. `12.23`</td></tr><tr><td>**greeks** <span class=\"ws-data-type ws-small-font\">object</span> \nOptions Greeks.\n<div style=\"height: 10px\"></div><table><tr><td style=\"background-color: white\">**GREEKS OBJECT**</td></tr><tr><td>**delta** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOption's Delta. </td></tr><tr><td>**theta** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOption's Theta. </td></tr><tr><td>**gamma** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOption's Rho. </td></tr><tr><td>**rho** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOption's Rho. </td></tr><tr><td>**vega** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOption's Vega. </td></tr><tr><td>**iv** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nImplied volatility. </td></tr></table></table>"
  },
  "cols": 1,
  "rows": 3
}
[/block]
<details>
<summary>Example</summary>

```json
{
	"channel": "positions",
	"data": {
		"timestamp": "1673671845685460000",
		"positions": [
			{
				"instrument_id": 8,
				"instrument_name": "ETH-14JAN23-1500-P",
				"amount": "2",
				"mark_price": "2",
				"greeks": {
					"delta": "0.540531375408708",
					"theta": "-0.9224266733203602",
					"gamma": "0.0010828257944813621",
					"rho": "1.2586305929021393",
					"vega": "2.466304065911212",
					"iv": "0.5898161402416873"
				}
			}
		]
	}
}

```

</details>
<br>