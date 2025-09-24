---
title: Fills Channel (Private)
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
Clients can subscribe to fills on their orders on the fills channel.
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
    "0-0": "auth.acc",
    "0-1": "String",
    "1-0": "auth.key",
    "1-1": "String",
    "0-2": "The account address to subscribe the orders on.",
    "1-2": "The API key of the address."
  },
  "cols": 3,
  "rows": 2
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"auth\": {\n    \"acc\": \"INSERT_ACCOUNT\",\n    \"key\": \"INSERT_KEY\"\n  },\n  \"op\": \"subscribe\",\n  \"channel\": \"fills\"\n}",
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
    "0-0": "status",
    "0-1": "\"ok\" | \"error\"",
    "0-2": "Status of the message. This would return \"ok\" when the subscription is successful, while returning \"error\" when the subscription is not successful.",
    "1-0": "timestamp",
    "1-1": "String",
    "1-2": "Unix timestamp when the server sends the message in nanoseconds.",
    "2-0": "data.orders.amount",
    "3-0": "data.orders.average_price",
    "4-0": "data.orders.direction",
    "5-0": "data.orders.fill_amount",
    "6-0": "data.orders.instrument_id",
    "7-0": "data.orders.limit_price",
    "8-0": "data.orders.maker",
    "9-0": "data.orders.order_id",
    "10-0": "data.orders.order_state",
    "11-0": "data.orders.order_type",
    "2-1": "String",
    "3-1": "String",
    "4-1": "\"buy\" | \"sell\"",
    "5-1": "String",
    "6-1": "Integer",
    "7-1": "String",
    "8-1": "String",
    "9-1": "String",
    "10-1": "\"open\" | \"cancelled\" | \"filled\"  \"partial_filled\"",
    "11-1": "\"limit\" | \"market\"",
    "2-2": "The quantity of contracts for the order.",
    "3-2": "Average price of the trade if the order is filled.",
    "4-2": "The direction of the order. \"buy\" if long, \"sell\" if short.",
    "5-2": "Fill amount if the order is filled.",
    "6-2": "Instrument ID for the order.",
    "7-2": "Limit price of the order.",
    "8-2": "Creator of the order.",
    "9-2": "ID of the order.",
    "10-2": "State of the order.",
    "11-2": "Type of the order."
  },
  "cols": 3,
  "rows": 12
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"status\": \"ok\",\n  \"channel\": \"fills\",\n  \"timestamp\": \"1663851681115049122\",\n  \"data\": {\n    \"orders\": [\n      {\n        \"amount\": \"10\",\n        \"average_price\": \"0\",\n        \"direction\": \"buy\",\n        \"fill_amount\": \"5\",\n        \"instrument_id\": 11235,\n        \"limit_price\": \"10\",\n        \"maker\": \"0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13\",\n        \"order_id\": \"0x98b2648877c50ac07341e4293afb424a008abdc870f2b8b1bb67f19dd269b982\",\n        \"order_state\": \"partial_fill\",\n        \"order_type\": \"limit\"\n      }\n    ]\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]