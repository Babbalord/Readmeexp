---
title: PUBLISH Cancel Order
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Cancel an order. </span>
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
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span> \nRequest ID, an arbitrary integer to link requests with responses. Eg. `1`",
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>\nOperation code: `cancel_order`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**order_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nOrder ID to be cancelled. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`"
  },
  "cols": 1,
  "rows": 3
}
[/block]
<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "op": "cancel_order",
  "data": {
    "order_id": "0xa907d8c3037289f5b38c94760c06ae436566e600884d09cbeee2ef2c64b2695d"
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
    "2-0": "<span class=\"ws-small-font\">data.</span>**success** <span class=\"ws-data-type ws-small-font\">boolean</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nTrue if cancel is successful.",
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span> \nResponse ID, an arbitrary integer to link requests with responses. Eg. `1`"
  },
  "cols": 1,
  "rows": 3
}
[/block]
<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "data": {
    "order_id": "0xa907d8c3037289f5b38c94760c06ae436566e600884d09cbeee2ef2c64b2695d",
    "success": true,
  }
}
```

</details>
<br>