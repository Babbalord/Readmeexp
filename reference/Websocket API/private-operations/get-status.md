---
title: PUBLISH Status
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Get available channels to subscribe to.</span>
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
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code: `status`"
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
	"id": 1,
	"op": "status"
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
    "1-0": "<span class=\"ws-small-font\">data.</span>**account** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAccount's Ethereum address.. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**subscriptions** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nArray of available channels to subscribe to. Eg. `orderbook:ETH-27JAN23-1050-P`"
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
    "id": 1,
    "data": {
        "account": "0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b",
        "subscriptions": ["orderbook:ETH-27JAN23-1050-P"]
    }
}
```

</details>
<br>