---
title: Positions Channel (Private)
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Clients can subscribe to updates to their existing positions with the `positions` channel.
[block:api-header]
{
  "title": "Subscription Channel"
}
[/block]
The positions channel can be subscribed with `positions`.

Example:
[block:code]
{
  "codes": [
    {
      "code": "{\"op\":\"subscribe\", \"data\": [\"positions\"]}",
      "language": "json"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "Authentication required",
  "body": "The positions channel can only be subscribed if you are authenticated. See [websocket authentication](https://docs.aevo.xyz/reference/websocket-authentication)."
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
    "0-0": "channel",
    "0-1": "String",
    "0-2": "Channel subscribed, e.g. \"positions\"",
    "1-0": "data.timestamp",
    "1-1": "String",
    "1-2": "Last updated Unix timestamp, in nanoseconds",
    "2-0": "data.positions.instrument_id",
    "2-1": "Integer",
    "2-2": "Instrument ID",
    "3-0": "data.tickers.position",
    "3-1": "String",
    "3-2": "Position size. Can be negative."
  },
  "cols": 3,
  "rows": 4
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"channel\": \"positions\",\n    \"data\": {\n        \"timestamp\": \"1673439769124222686\",\n        \"positions\": {\n            \"ETH-31MAR23-1350-C\": {\n                \"instrument_id\": 165,\n                \"position\": \"-5\"\n            }\n        }\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]