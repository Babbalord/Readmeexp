---
title: SUBSCRIBE Orderbook Throttled (NEW)
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div><span
  class="ws-description"> Returns the orderbook snapshot during the initial
  subscription. Subsequently, returns orderbook difference when there is any
  created order, matched order or cancelled order. Note: The messages send are
  throttled by 100ms OR 500ms by default</span>
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<span class="ws-small-font">**UPDATE TIME**</span>

<span class="ws-data-type ws-small-font">**100ms** OR **500ms**</span>

<span class="ws-small-font">**REQUEST**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code allowed values: `subscribe` `unsubscribe`",
    "1-0": "**data** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name in the format `orderbook-100ms:SYMBOL`. Eg. `orderbook-100ms:ETH-31MAR23-1350-C`"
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

```json 100ms
{
	"op":"subscribe", 
	"data": ["orderbook-100ms:ETH-31MAR23-1350-C"]
}
```
```json 500ms
{
	"op":"subscribe", 
	"data": ["orderbook-500ms:ETH-31MAR23-1350-C"]
}
```

<br />

<span class="ws-small-font">**RESPONSE**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**channel** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name in the format `orderbook-100ms:INSTRUMENT_NAME`. Eg. `orderbook-100ms:ETH-31MAR23-1350-C`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of orderbook message. Allowed values: `snapshot` `update`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument symbol. Eg. ` ETH-24DEC22-1250-C`",
    "4-0": "<span class=\"ws-small-font\">data.</span>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of instrument. Allowed values: `OPTION` `PERPETUAL`",
    "5-0": "<span class=\"ws-small-font\">data.</span>**bids** <span class=\"ws-data-type ws-small-font\">array of arrays</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nArray of 3 elements - price in USD, contract amount and order IV. Eg.`[[\"1\", \"10\", \"0.75\"]]`",
    "6-0": "<span class=\"ws-small-font\">data.</span>**asks** <span class=\"ws-data-type ws-small-font\">array of arrays</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nArray of 3 elements - price in USD, contract amount and order IV. Eg.`[[\"1\", \"10\", \"0.85\"]]`",
    "7-0": "<span class=\"ws-small-font\">data.</span>**last_updated** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nLast updated timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "8-0": "<span class=\"ws-small-font\">data.</span>**checksum** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nPayload checksum. Eg. `1321749405`"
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
    "channel": "orderbook-100ms:ETH-31MAR23-1350-C",
    "data": {
      	"type": "update",
        "instrument_id": "165",
        "instrument_name": "ETH-31MAR23-1350-C",
        "instrument_type": "OPTION",  
        "bids": [
            [
                "1",
                "10",
              	"0.75"
            ]
        ],
        "asks": [
            [
                "10",
                "1",
              	"0.85"
            ]
        ],
        "last_updated": "1673436052887313432",
        "checksum": "1321749405"
    }
}
```

<br />

> 📘 Note!
> 
> Bid or ask contract amount can be 0. This indicates that the price level has been removed from the orderbook.