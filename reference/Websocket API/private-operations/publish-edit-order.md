---
title: PUBLISH Edit Order
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div><span
  class="ws-description"> Edit an existing order </span>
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
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span>  \nRequest ID, an arbitrary integer to link requests with responses. Eg. `1`",
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code:  `edit_order`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder ID to be edited. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**instrument** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "4-0": "<span class=\"ws-small-font\">data.</span>**maker** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAccount's Ethereum address.. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`",
    "5-0": "<span class=\"ws-small-font\">data.</span>**is_buy** <span class=\"ws-data-type ws-small-font\">boolean</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrue for long order, false for short order. Eg. `12`",
    "6-0": "<span class=\"ws-small-font\">data.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nNumber of contracts. In 6 decimals fixed number. Eg. `1000000`",
    "7-0": "<span class=\"ws-small-font\">data.</span>**limit_price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder limit price. In 6 decimals fixed number. Eg. `1000000`",
    "8-0": "<span class=\"ws-small-font\">data.</span>**salt** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nA randomly generated number to guarantee transaction uniqueness. Eg. `12345678`",
    "9-0": "<span class=\"ws-small-font\">data.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span>  \nTimestamp used in order signing in UNIX timestamp in seconds.. Eg. `1680249600`",
    "10-0": "<span class=\"ws-small-font\">data.</span>**signature** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nHash of order payload signature signed by the account.",
    "11-0": "<span class=\"ws-small-font\">data.</span>**post_only** <span class=\"ws-data-type ws-small-font\">boolean</span>  \nFlag to indicate that the order is a maker order, or is immediately rejected if it is a taker order.",
    "12-0": "<span class=\"ws-small-font\">data.</span>**time_in_force** <span class=\"ws-data-type ws-small-font\">string</span>  \nCan be set to GTC or IOC (GTC is set by default)",
    "13-0": "<span class=\"ws-small-font\">data.</span>**mmp** <span class=\"ws-data-type ws-small-font\">boolean</span>  \nFlag to include the order into MMP (false by default)"
  },
  "cols": 1,
  "rows": 14,
  "align": [
    "left"
  ]
}
[/block]

<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "op": "edit_order",
  "data": {
    "order_id": "0xa907d8c3037289f5b38c94760c06ae436566e600884d09cbeee2ef2c64b2695d",
    "instrument": "11235",
    "maker": "0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13",
    "is_buy": true,
    "amount": "10000000",
    "limit_price": "10000000",
    "salt": "1",
    "signature": "0x8aecd6e002780a08dc623233c4bf26f217d13483bf5d75dba49eb4eda865630631505f3dda0294c4f0b8d6b2357f2c2dc5d3c2106aed6e77e88785a6daf602701b"
  }
}
```

</details>
<br>

<span class="ws-small-font">**RESPONSE**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span>  \nResponse ID, an arbitrary integer to link requests with responses. Eg. `1`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder ID is the hash of the order payload. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**account** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAccount's Ethereum address. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "4-0": "<span class=\"ws-small-font\">data.</span>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument name. Eg. `ETH-24DEC22-1250-C`",
    "5-0": "<span class=\"ws-small-font\">data.</span>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of instrument. Allowed values: `OPTION` `PERPETUAL`",
    "6-0": "<span class=\"ws-small-font\">data.</span>**expiry** <span class=\"ws-data-type ws-small-font\">string</span>  \nOption expiry in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "7-0": "<span class=\"ws-small-font\">data.</span>**strike** <span class=\"ws-data-type ws-small-font\">string</span>  \nOption strike price. Eg. `2500`",
    "8-0": "<span class=\"ws-small-font\">data.</span>**option_type** <span class=\"ws-data-type ws-small-font\">string</span>  \nType of option contract. Allowed values: `call` `put`",
    "9-0": "<span class=\"ws-small-font\">data.</span>**order_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder type. Allowed values: `limit` `market`",
    "10-0": "<span class=\"ws-small-font\">data.</span>**order_status** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder status. Allowed values: `opened` `cancelled` `partial` `filled`",
    "11-0": "<span class=\"ws-small-font\">data.</span>**side** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrade side. Allowed values: `buy` `sell`",
    "12-0": "<span class=\"ws-small-font\">data.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount of contracts. Eg. `12.23`",
    "13-0": "<span class=\"ws-small-font\">data.</span>**price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nPrice in USD. Eg. `12.23`",
    "14-0": "<span class=\"ws-small-font\">data.</span>**filled** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount filled. Eg. `10.4`",
    "15-0": "<span class=\"ws-small-font\">data.</span>**initial_margin** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nMargin required to keep an open order. Eg. `12.23`",
    "16-0": "<span class=\"ws-small-font\">data.</span>**avg_price** <span class=\"ws-data-type ws-small-font\">string</span>  \nAverage execution price in USD. Eg. `12.23`",
    "17-0": "<span class=\"ws-small-font\">data.</span>**created_timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nCreated timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "18-0": "<span class=\"ws-small-font\">data.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nResponse timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "19-0": "<span class=\"ws-small-font\">data.</span>**system_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nSystem type where the order is created. Orders created via websocket will default to `API`."
  },
  "cols": 1,
  "rows": 20,
  "align": [
    "left"
  ]
}
[/block]

<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "data": {
    "order_id": "0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8",
    "account": "0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b",
    "instrument_id": "12",
    "instrument_name": "ETH-30JUN23-1600-C",
    "instrument_type": "OPTION",
    "option_type": "put",
    "expiry": "1680249600000000000",
    "strike": "2500",
    "order_type": "limit",
    "order_status": "filled",
    "side": "buy",
    "amount": "12.23",
    "price": "12.34",
    "filled": "12.23",
    "initial_margin": "12.23",
    "avg_price":"12.23",
    "created_timestamp": "1680249600000000000",
    "timestamp": "1680249600000000000",
    "system_type": "API"
  }
}
```

</details>
<br>