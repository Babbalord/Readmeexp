---
title: Orders Channel (Private)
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
Clients can subscribe to updates to their orders on the orders channel.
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
      "code": "{\n  \"auth\": {\n    \"acc\": \"INSERT_ACCOUNT\",\n    \"key\": \"INSERT_KEY\"\n  },\n  \"op\": \"subscribe\",\n  \"channel\": \"orders\"\n}",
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
    "0-0": "timestamp",
    "0-1": "String",
    "0-2": "Unix timestamp when the server sends the message in nanoseconds.",
    "1-0": "data.orders.amount",
    "2-0": "data.orders.average_price",
    "3-0": "data.orders.direction",
    "4-0": "data.orders.fill_amount",
    "5-0": "data.orders.instrument_id",
    "6-0": "data.orders.limit_price",
    "7-0": "data.orders.maker",
    "8-0": "data.orders.order_id",
    "9-0": "data.orders.order_state",
    "10-0": "data.orders.order_type",
    "1-1": "String",
    "2-1": "String",
    "3-1": "\"buy\" | \"sell\"",
    "4-1": "String",
    "5-1": "Integer",
    "6-1": "String",
    "7-1": "String",
    "8-1": "String",
    "9-1": "\"open\" | \"cancelled\" | \"filled\"",
    "10-1": "\"limit\" | \"market\"",
    "1-2": "The quantity of contracts for the order.",
    "2-2": "Average price of the trade if the order is filled.",
    "3-2": "The direction of the order. \"buy\" if long, \"sell\" if short.",
    "4-2": "Fill amount if the order is filled.",
    "5-2": "Instrument ID for the order.",
    "6-2": "Limit price of the order.",
    "7-2": "Creator of the order.",
    "8-2": "ID of the order.",
    "9-2": "State of the order.",
    "10-2": "Type of the order."
  },
  "cols": 3,
  "rows": 11
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"channel\": \"orders\",\n\t\"data\": {\n\t\t\"timestamp\": \"1673671845685460000\",\n\t\t\"orders\": [\n\t\t\t{\n\t\t\t\t\"id\": \"0xbc39f8c0dd85c0f7059124b2d2c6c2ec87f4a0e748ae21c66e98fbfa1974981e\",\n\t\t\t\t\"account_id\": \"0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266\",\n\t\t\t\t\"instrument_name\": \"ETH-14JAN23-1500-P\",\n\t\t\t\t\"instrument_id\": 8,\n\t\t\t\t\"order_type\": \"limit\",\n\t\t\t\t\"side\": \"ask\",\n\t\t\t\t\"size\": \"2\",\n\t\t\t\t\"price\": \"1200\",\n\t\t\t\t\"filled\": \"0\",\n\t\t\t\t\"created_timestamp\": 1673671845684502000\n\t\t\t}\n\t\t]\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]