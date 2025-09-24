---
title: Trades Channel (Public)
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Clients can subscribe to an instrument's trades with the `trade` channel. At this point of development, trade updates are sent on every update and are not conflated into intervals.
[block:api-header]
{
  "title": "Subscription Parameters"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "instrument",
    "0-1": "String",
    "0-2": "The instrument name. For example, `ETH-30DEC22-1500-C`"
  },
  "cols": 3,
  "rows": 1
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\"op\": \"subscribe\", \"channel\": \"trade\", \"data\": {\"instrument\": \"ETH-30DEC22-1500-C\"}}",
      "language": "json"
    }
  ]
}
[/block]
---
[block:api-header]
{
  "title": "Subscription Messages"
}
[/block]

[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "trade_id",
    "0-1": "String",
    "0-2": "ID of the trade.",
    "1-0": "instrument_name",
    "1-1": "String",
    "1-2": "Instrument name.",
    "2-0": "instrument_id",
    "2-1": "Int",
    "2-2": "The internal ID used to identify the instrument.",
    "3-0": "timestamp",
    "3-1": "String",
    "3-2": "The timestamp of the ticker update.",
    "4-0": "price",
    "5-0": "size",
    "5-1": "String",
    "4-1": "String",
    "4-2": "Average price of the trade.",
    "5-2": "The matched trade size.",
    "6-0": "direction",
    "6-1": "\"buy\" | \"sell\"",
    "6-2": "The direction of the taker order."
  },
  "cols": 3,
  "rows": 7
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"status\": \"ok\",\n    \"channel\": \"trade\",\n    \"timestamp\": \"1663748118073822949\",\n    \"data\": {\n        \"trade_id\": \"0x513fd31bd988e0e590c967cf758c5804df34456b30f805bb1fa9eb535c419491\",\n        \"instrument_name\": \"ETH-30DEC22-1500-C\",\n        \"instrument_id\": 10921,\n        \"timestamp\": \"1663748118073822949\",\n        \"price\": \"429.08775\",\n        \"size\": \"1\"\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]