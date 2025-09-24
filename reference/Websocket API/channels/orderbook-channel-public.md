---
title: Orderbook Channel (Public)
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
Clients can subscribe to an instrument's orderbook updates with the `orderbook` channel. At this point of development, orderbook updates are sent on every update and are not conflated into intervals.
[block:api-header]
{
  "title": "Subscription Channel"
}
[/block]
The orderbook channel can be subscribed with `orderbook:INSTRUMENT_NAME`.

Example:
[block:code]
{
  "codes": [
    {
      "code": "{\"op\":\"subscribe\", \"data\": [\"orderbook:ETH-31MAR23-1350-C\"]}",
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
### Initial Snapshot

An initial snapshot of the orderbook (all price levels) are sent to the client on subscription.
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "2-0": "data.timestamp",
    "2-1": "String",
    "2-2": "Unix timestamp of the last orderbook update in nanoseconds",
    "3-0": "data.instrument",
    "3-1": "String",
    "3-2": "Instrument name",
    "4-0": "data.instrument_id",
    "4-1": "String",
    "4-2": "Instrument ID",
    "5-0": "data.bids",
    "5-1": "Array<Price, Size>",
    "5-2": "Array of bid orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`",
    "0-0": "type",
    "0-1": "\"snapshot\"",
    "0-2": "The type of orderbook message. This is either \"snapshot\" or \"update\" for subsequent orderbook diffs",
    "1-0": "channel",
    "1-1": "String",
    "1-2": "The instrument name. For example, `ETH-31MAR23-1350-C`",
    "6-0": "data.asks",
    "6-1": "Array<Price, Size>",
    "7-0": "data.checksum",
    "7-2": "Checksum of the orderbook. Please see the section below on how checksums are computed",
    "6-2": "Array of ask orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`",
    "7-1": "String"
  },
  "cols": 3,
  "rows": 8
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"channel\": \"orderbook:ETH-31MAR23-1350-C\",\n    \"data\": {\n        \"timestamp\": \"1673436052887313432\",\n        \"instrument\": \"ETH-31MAR23-1350-C\",\n        \"instrument_id\": 165,\n        \"bids\": [\n            [\n                \"1\",\n                \"10\"\n            ]\n        ],\n        \"asks\": [\n            [\n                \"10\",\n                \"1\"\n            ]\n        ]\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]
### Orderbook Diff Updates

For every orderbook update (i.e. a matched trade, a resting order created, an order cancelled), an orderbook diff update is sent out to subscribers of the channel.

[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "2-0": "data.timestamp",
    "2-1": "String",
    "2-2": "Unix timestamp of the last orderbook update in nanoseconds",
    "3-0": "data.instrument",
    "3-1": "String",
    "3-2": "Instrument name",
    "4-0": "data.instrument_id",
    "4-1": "String",
    "4-2": "Instrument ID",
    "5-0": "data.bids",
    "5-1": "Array<Price, Size>",
    "5-2": "Array of bid orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`",
    "0-0": "type",
    "0-1": "\"update\"",
    "0-2": "The type of orderbook message. This is either \"snapshot\" or \"update\" for subsequent orderbook diffs",
    "1-0": "channel",
    "1-1": "String",
    "1-2": "The instrument name. For example, `ETH-31MAR23-1350-C`",
    "6-0": "data.asks",
    "6-1": "Array<Price, Size>",
    "7-0": "data.checksum",
    "7-2": "Checksum of the orderbook. Please see the section below on how checksums are computed",
    "6-2": "Array of ask orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`",
    "7-1": "String"
  },
  "cols": 3,
  "rows": 8
}
[/block]

Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"channel\": \"orderbook:ETH-31MAR23-1350-C\",\n    \"data\": {\n        \"timestamp\": \"1673436052887313432\",\n        \"instrument\": \"ETH-31MAR23-1350-C\",\n        \"instrument_id\": 165,\n        \"bids\": [\n            [\n                \"1\",\n                \"10\"\n            ]\n        ],\n        \"asks\": [\n            [\n                \"10\",\n                \"1\"\n            ]\n        ]\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "Update Sizes",
  "body": "In this example, the size of the resting bid at price $10 is updated to 100 contracts. This can be a result of any combination of orders being matched, created, or cancelled.\n\nThe size can also be updated to 0, to indicate that the price level is removed from the orderbook."
}
[/block]
---
[block:api-header]
{
  "title": "Orderbook Checksum"
}
[/block]
Every orderbook message contains a 32-bit integer checksum (represented as a base-10 string). This checksum is used to compare a client's orderbook state versus the matching engine's orderbook state.

Should these checksums differ between client and server, the Websocket client is encouraged to re-subscribe to the channel to fetch the new orderbook snapshot in order to re-build the orderbook state.

**Format:**

The preimage of the checksum is generated by concatenating each order's price and size, sorted by their price levels. Only the **best 100 price levels** are included for purposes of checksumming.

`<best_bid_price>:<best_bid_size>:<best_ask_price>:<best_ask_size>:<second_best_bid_price>:<second_best_bid_size>:...`

For example, the orderbook `{ "bids": ["9", "2"]], "asks": [["10", "1"] }`, would be formatted to:

`9:2:10:1`
[block:callout]
{
  "type": "info",
  "title": "Formatting Price",
  "body": "Price strings are concatenated as-is. There is no rounding up or down, or zero-padding the number. If the price returned is `5.01`, `5.01` should be concatenated, not `5.010`."
}
[/block]
Please see the Python example below for computing an orderbook's checksum:
[block:code]
{
  "codes": [
    {
      "code": "import zlib\n\ndef checksum(bids, asks):\n    preimage = \"\"\n    iterations = max(len(bids), len(asks))\n\n    for index in range(min(iterations, 100)):\n        if len(bids) > index:\n            price, size = bids[index]\n            preimage += price + \":\" + size + \":\"\n\n        if len(asks) > index:\n            price, size = asks[index]\n            preimage += price + \":\" + size + \":\"\n    \n    preimage = preimage[:-1] # strip last colon\n    crc = zlib.crc32(preimage.encode(\"utf8\")) & 0xFFFFFFFF\n    return crc\n\nprint(checksum([[\"9\", \"2\"]], [[\"10\", \"1\"]])) # 1226559413",
      "language": "python"
    }
  ]
}
[/block]