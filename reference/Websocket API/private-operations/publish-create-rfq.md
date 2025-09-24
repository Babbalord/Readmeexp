---
title: PUBLISH Create RFQ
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
    "1-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code: `create_rfq`",
    "2-0": "<span class=\"ws-small-font\">data.rfqs.</span>**instrument** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "3-0": "<span class=\"ws-small-font\">data.rfqs.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nNumber of contracts. In 6 decimals fixed number. Eg. `1000000`"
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
    "op": "create_rfq",
    "data": [
        {
            "instrument_id": 3657,
            "amount": "100000000"
        }
    ]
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
    "2-0": "<span class=\"ws-small-font\">data.rfqs.</span>**instrument_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID number. Eg. `12`",
    "3-0": "<span class=\"ws-small-font\">data.rfqs.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount of contracts. Eg. `12.23`"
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
    "data": {
        "rfq_block_id": "480e01dc0f624888af1c239091d6c805",
        "rfqs": [
            {
                "amount": "100000000",
                "instrument_id": 3657
            }
        ]
    }
}
```

</details>
<br>