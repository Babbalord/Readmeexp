---
title: PUBLISH Cancel All Orders
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div><span
  class="ws-description"> Cancels all orders.  Optionally, you can specify an
  instrument type to cancel only orders for that instrument type.</span>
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
    "0-0": "**id** <span class=\"ws-data-type ws-small-font\">integer</span>  \nRequest ID, an arbitrary integer to link requests with responses. Eg. `1`",
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code: `cancel_all_orders`",
    "2-0": "<span class=\"ws-small-font\">data.</span>**instrument_type** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">optional</span>  \nInstrument Type: e.g. `OPTION` or `PERPETUAL`",
    "3-0": "<span class=\"ws-small-font\">data.</span>**asset** <span class=\"ws-data-type ws-small-font\"> string</span> <span class=\"ws-required-tag ws-small-font\">optional</span>  \nAsset: e.g. `ETH`"
  },
  "cols": 1,
  "rows": 4,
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
  "op": "cancel_all_orders",
  "data": {
    "instrument_type": "OPTION",
    "asset": "ETH"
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
    "1-0": "<span class=\"ws-small-font\">data.</span>**success** <span class=\"ws-data-type ws-small-font\">boolean</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTrue if cancel is successful.",
    "2-0": "<span class=\"ws-small-font\">data.</span>**order_ids** <span class=\"ws-data-type ws-small-font\">array of strings</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nReturns a list of order ids that were successfully cancelled."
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
    "success": true,
    "orders_ids": [
      "0xc0653e811ee2dd55d5265104a65e08ce31d4570cf46e0cda77555ecd2ce00874",
      "0x2192bb429415e838367e553446574be218091af997c34ccf3fa407ff644c0376"
    ]
  }
}
```

</details>
<br>