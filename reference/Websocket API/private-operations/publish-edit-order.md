---
title: PUBLISH Edit Order
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Edit an order. </span>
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
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>\nOperation code: `edit_order`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**instrument** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nInstrument ID number. Eg. `12`",
    "4-0": "<span class=\"ws-small-font\">data.</span>**maker** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nAccount's Ethereum address.. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`",
    "5-0": "<span class=\"ws-small-font\">data.</span>**is_buy** <span class=\"ws-data-type ws-small-font\">boolean</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nTrue for long order, false for short order. Eg. `true`",
    "6-0": "<span class=\"ws-small-font\">data.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nNumber of contracts. In 6 decimals fixed number. Eg. `1000000`",
    "7-0": "<span class=\"ws-small-font\">data.</span>**limit_price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOrder limit price. In 6 decimals fixed number. Eg. `1000000`",
    "8-0": "<span class=\"ws-small-font\">data.</span>**salt** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nA randomly generated number to guarantee transaction uniqueness. Eg. `12345678`",
    "9-0": "<span class=\"ws-small-font\">data.</span>**signature** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nHash of order payload signature signed by the account.",
    "2-0": "<span class=\"ws-small-font\">data.</span>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOrder ID to be edited. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`",
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span> \nRequest ID, an arbitrary integer to link requests with responses. Eg. `1`"
  },
  "cols": 1,
  "rows": 10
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
    "1-0": "<span class=\"ws-small-font\">data.</span>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOrder ID is the hash of the order payload. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**avg_price** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nAverage price executed. Eg. `12.23`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**filled** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nAmount filled. Eg. `12.23`",
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span> \nResponse ID, an arbitrary integer to link requests with responses. Eg. `1`"
  },
  "cols": 1,
  "rows": 4
}
[/block]
<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "data": {
    "order_id": "0xa907d8c3037289f5b38c94760c06ae436566e600884d09cbeee2ef2c64b2695d",
    "avg_price": "1",
    "filled": "10",
  }
}
```

</details>
<br>