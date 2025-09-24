---
title: PUBLISH Create Quote RFQ
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Create an order. </span>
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
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code: `quote_rfq`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**rfq_block_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nRFQ block ID. Eg. `3a8daf535a2b4d6db360aa6d717ff6d9`",
    "3-0": "<span class=\"ws-small-font\">data.orders.</span>**instrument** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "4-0": "<span class=\"ws-small-font\">data.orders..</span>**maker** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAccount's Ethereum address.. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`",
    "5-0": "<span class=\"ws-small-font\">data.orders.</span>**is_buy** <span class=\"ws-data-type ws-small-font\">boolean</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrue for long order, false for short order. Eg. `12`",
    "6-0": "<span class=\"ws-small-font\">data.orders.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nNumber of contracts. In 6 decimals fixed number. Eg. `1000000`",
    "7-0": "<span class=\"ws-small-font\">data.orders.</span>**limit_price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder limit price. In 6 decimals fixed number. Eg. `1000000`",
    "8-0": "<span class=\"ws-small-font\">data.orders.</span>**salt** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nA randomly generated number to guarantee transaction uniqueness. Eg. `12345678`",
    "9-0": "<span class=\"ws-small-font\">data.orders.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span>  \nTimestamp used in order signing in UNIX timestamp in seconds.. Eg. `1680249600`",
    "10-0": "<span class=\"ws-small-font\">data.orders.</span>**signature** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nHash of order payload signature signed by the account.",
    "11-0": "<span class=\"ws-small-font\">data.orders.</span>**post_only** <span class=\"ws-data-type ws-small-font\">boolean</span>  \nFlag to indicate that the order is a maker order, or is immediately rejected if it is a taker order.",
    "12-0": "<span class=\"ws-small-font\">data.orders.</span>**time_in_force** <span class=\"ws-data-type ws-small-font\">string</span>  \nCan be set to GTC or IOC (GTC is set by default)",
    "13-0": "<span class=\"ws-small-font\">data.orders.</span>**mmp** <span class=\"ws-data-type ws-small-font\">boolean</span>  \nFlag to include the order into MMP (false by default)"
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
    "op": "quote_rfq",
    "id": 1,
    "data": {
        "rfq_block_id": "3a8daf535a2b4d6db360aa6d717ff6d9",
        "orders": [
            {
                "instrument": "11235",
                "maker": "0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13",
                "is_buy": true,
                "amount": "10000000",
                "limit_price": "10000000",
                "salt": "1",
                "signature": "0x8aecd6e002780a08dc623233c4bf26f217d13483bf5d75dba49eb4eda865630631505f3dda0294c4f0b8d6b2357f2c2dc5d3c2106aed6e77e88785a6daf602701b"
            }
        ]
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
    "1-0": "<span class=\"ws-small-font\">data.</span>**rfq_block_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nRFQ Block ID. Eg. `480e01dc0f624888af1c239091d6c805`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**quote_rfq_block_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nQuote ID. Eg. `bec21d340cd64cce8cb9774202ebf962`",
    "3-0": "<span class=\"ws-small-font\">data.orders.</span>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder ID is the hash of the order payload. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`",
    "4-0": "<span class=\"ws-small-font\">data.orders.</span>**account** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAccount's Ethereum address. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`",
    "5-0": "<span class=\"ws-small-font\">data.orders.</span>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "6-0": "<span class=\"ws-small-font\">data.orders.</span>**instrument_name** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument name. Eg. `ETH-24DEC22-1250-C`",
    "7-0": "<span class=\"ws-small-font\">data.orders.</span>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nType of instrument. Allowed values: `OPTION` `PERPETUAL`",
    "8-0": "<span class=\"ws-small-font\">data.orders.</span>**expiry** <span class=\"ws-data-type ws-small-font\">string</span>  \nOption expiry in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "9-0": "<span class=\"ws-small-font\">data.orders.</span>**strike** <span class=\"ws-data-type ws-small-font\">string</span>  \nOption strike price. Eg. `2500`",
    "10-0": "<span class=\"ws-small-font\">data.orders.</span>**option_type** <span class=\"ws-data-type ws-small-font\">string</span>  \nType of option contract. Allowed values: `call` `put`",
    "11-0": "<span class=\"ws-small-font\">data.orders.</span>**order_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder type. Allowed values: `limit` `market`",
    "12-0": "<span class=\"ws-small-font\">data.orders.</span>**order_status** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nOrder status. Allowed values: `opened` `cancelled` `partial` `filled`",
    "13-0": "<span class=\"ws-small-font\">data.orders.</span>**side** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrade side. Allowed values: `buy` `sell`",
    "14-0": "<span class=\"ws-small-font\">data.orders.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount of contracts. Eg. `12.23`",
    "15-0": "<span class=\"ws-small-font\">data.orders.</span>**price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nPrice in USD. Eg. `12.23`",
    "16-0": "<span class=\"ws-small-font\">data.orders.</span>**filled** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount filled. Eg. `10.4`",
    "17-0": "<span class=\"ws-small-font\">data.orders.</span>**initial_margin** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nMargin required to keep an open order. Eg. `12.23`",
    "18-0": "<span class=\"ws-small-font\">data.orders.</span>**avg_price** <span class=\"ws-data-type ws-small-font\">string</span>  \nAverage execution price in USD. Eg. `12.23`",
    "19-0": "<span class=\"ws-small-font\">data.orders.</span>**created_timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nCreated timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "20-0": "<span class=\"ws-small-font\">data.orders.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nResponse timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "21-0": "<span class=\"ws-small-font\">data.orders.</span>**system_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nSystem type where the order is created. Orders created via websocket will default to `API`."
  },
  "cols": 1,
  "rows": 22,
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
        "rfq_block_id": "3a8daf535a2b4d6db360aa6d717ff6d9",
        "quote_rfq_block_id": "bec21d340cd64cce8cb9774202ebf962",
        "orders": [
            {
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
        ]
    }
}
```

</details>
<br>