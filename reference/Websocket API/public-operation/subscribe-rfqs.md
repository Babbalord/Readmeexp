---
title: SUBCRIBE RFQs
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Returns matched order details. </span>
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
    "0-0": "**op** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nOperation code allowed values: `subscribe` `unsubscribe`",
    "1-0": "**data** <span class=\"ws-data-type ws-small-font\">array of strings</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name in the format `rfqs`"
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
 	"op":"subscribe", 
 	"data": ["rfqs"]
}
```

</details>
<br>

<span class="ws-small-font">**RESPONSE**</span>

[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "**channel** <span class=\"ws-data-type ws-small-font\">string</span>  <span class=\"ws-required-tag ws-small-font\">required</span>  \nChannel name in the format `rfqs`",
    "1-0": "<span class=\"ws-small-font\">data.</span>**timestamp** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nTimestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`",
    "2-0": "<span class=\"ws-small-font\">data.rfqs.</span>**status** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nRFQ status. E.g. `opened | cancelled | rejected | filled | partial`",
    "3-0": "<span class=\"ws-small-font\">data.rfqs.</span>**rfq_block_id** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nRFQ Block ID. Eg. `480e01dc0f624888af1c239091d6c805`",
    "4-0": "<span class=\"ws-small-font\">data.rfqs.instruments.</span>**amount** <span class=\"ws-data-type ws-small-font\">string</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nAmount of contracts. Eg. `10.4`",
    "5-0": "<span class=\"ws-small-font\">data.rfqs.instruments.</span>**instrument_id** <span class=\"ws-data-type ws-small-font\">integer</span> <span class=\"ws-required-tag ws-small-font\">required</span>  \nInstrument ID"
  },
  "cols": 1,
  "rows": 6,
  "align": [
    "left"
  ]
}
[/block]

<details>
<summary>Example</summary>

```json
{
    "channel": "rfqs",
    "data": {
        "timestamp": "1691044533856085345",
        "rfqs": [
            {
                "status": "opened",
                "rfq_block_id": "480e01dc0f624888af1c239091d6c805",
                "instruments": [
                    {
                        "amount": "100000000",
                        "instrument_id": 3657
                    }
                ]
            }
        ]
    }
}
```

</details>
<br>