---
title: PUBLISH Cancel All Orders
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
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>\nOperation code: `cancel_all_orders`"
  },
  "cols": 1,
  "rows": 2
}
[/block]
<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "op": "cancel_all_orders",
}
```

</details>
<br>

<span class="ws-small-font">**RESPONSE**</span>
[block:parameters]
{
  "data": {
    "1-0": "<span class=\"ws-small-font\">data.</span>**success** <span class=\"ws-data-type ws-small-font\">boolean</span> <span class=\"ws-required-tag ws-small-font\">required</span>\nTrue if cancel is successful.",
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span> \nResponse ID, an arbitrary integer to link requests with responses. Eg. `1`"
  },
  "cols": 1,
  "rows": 2
}
[/block]
<details>
<summary>Example</summary>

```json
{
  "id": 1,
  "data": {
    "success": true,
  }
}
```

</details>
<br>