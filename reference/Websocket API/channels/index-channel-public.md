---
title: Index Channel (Public)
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
Clients can subscribe to index price updates with the `index` channel. Index price updates are sent on every update and are not conflated into intervals.
[block:api-header]
{
  "title": "Subscription Channel"
}
[/block]
The orderbook channel can be subscribed with `index:<ASSET>`.

Example:
[block:code]
{
  "codes": [
    {
      "code": "{\"op\":\"subscribe\", \"data\": [\"index:ETH\"]}",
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
    "0-0": "channel",
    "0-1": "String",
    "0-2": "Channel subscribed, e.g. \"index:ETH\"",
    "1-0": "data.timestamp",
    "1-1": "String",
    "1-2": "Index price update Unix timestamp, in nanoseconds",
    "2-0": "data.price",
    "2-1": "String",
    "2-2": "Index price of the asset"
  },
  "cols": 3,
  "rows": 3
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"channel\": \"index:ETH\",\n    \"data\": {\n        \"timestamp\": \"1673438070391698947\",\n        \"price\": \"1337.16\"\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]