---
title: Private Operations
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
[block:callout]
{
  "type": "info",
  "title": "Requires authentication",
  "body": "These operations are only accessible with the use of an API key. Please read the instructions for [how to authenticate for the private Websocket APIs](https://docs.aevo.xyz/docs/websocket-authentication)."
}
[/block]

[block:api-header]
{
  "title": "create_order"
}
[/block]
Creates a limit order for an instrument.

  **Request**: 
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"create_order\"",
    "0-2": "Operation type",
    "1-0": "data.instrument",
    "1-1": "String",
    "1-2": "Internal instrument ID for the instrument. Note that this is not the same as the instrument's name (ETH-30DEC22-1500-P).",
    "2-0": "data.maker",
    "2-1": "String",
    "2-2": "Ethereum account address, e.g. `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`",
    "3-0": "data.isBuy",
    "3-1": "Boolean",
    "3-2": "This value is `true` if going long, `false` if going short.",
    "4-0": "data.amount",
    "4-1": "String",
    "5-0": "data.limitPrice",
    "5-1": "String",
    "4-2": "The amount of contracts bought/sold. This value is represented as a big number string, with 6 decimal places. If there are 10 contracts, it is \"10000000\".",
    "5-2": "The limit price of the order. This value is represented as a big number string, with 6 decimal places. If the price is $10, it is \"10000000\".",
    "6-0": "data.salt",
    "6-1": "String",
    "7-0": "data.signature",
    "7-1": "String",
    "6-2": "Random integer generated for signature.",
    "7-2": "Signature of the order."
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
      "code": "{\n  \"op\": \"create_order\",\n  \"data\": {\n    \"instrument\": \"11235\",\n    \"maker\": \"0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13\",\n    \"isBuy\": true,\n    \"amount\": \"10000000\",\n    \"limitPrice\": \"10000000\",\n    \"salt\": \"1\",\n    \"signature\": \"0x8aecd6e002780a08dc623233c4bf26f217d13483bf5d75dba49eb4eda865630631505f3dda0294c4f0b8d6b2357f2c2dc5d3c2106aed6e77e88785a6daf602701b\"\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]
**Response**
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "data.avg_price",
    "0-1": "String",
    "1-0": "data.fill_amount",
    "2-0": "data.order_id",
    "1-1": "String",
    "2-1": "String",
    "0-2": "Average price of the trade if the order is filled.",
    "1-2": "Fill amount if the order is filled.",
    "2-2": "ID of the order."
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
      "code": "{\n\t\"data\": {\n\t\t\"order_id\": \"0xa907d8c3037289f5b38c94760c06ae436566e600884d09cbeee2ef2c64b2695d\",\n\t\t\"avg_price\": \"0\",\n\t\t\"fill_amount\": \"0\",\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]
---
[block:api-header]
{
  "title": "cancel_order"
}
[/block]
Cancels an order.

**Request**:
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"cancel_order\"",
    "0-2": "Operation type",
    "1-2": "Order ID to be cancelled.",
    "1-0": "data.id",
    "1-1": "String"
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
      "code": "{\n  \"op\": \"cancel_order\",\n  \"data\": {\n    \"id\": \"0xda651f2d6d2c706b3d2c05ff28fcbd0c6cadae70586b90ac698e5c4b5286cb61\"\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]
**Response**

---
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"data\": {\n\t\t\"order_id\": \"0xda651f2d6d2c706b3d2c05ff28fcbd0c6cadae70586b90ac698e5c4b5286cb61\"\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "cancel_all_orders"
}
[/block]
Cancels all open orders that belong to an account.

**Request**:
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"cancel_all_orders\"",
    "0-2": "Operation type"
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
      "code": "{\n  \"op\": \"cancel_all_orders\"\n}",
      "language": "json"
    }
  ]
}
[/block]
**Response**
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"data\": {\n    \"success\": true\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]
---
[block:api-header]
{
  "title": "edit_order"
}
[/block]
Edits an existing order.

  **Request**: 
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"edit_order\"",
    "0-2": "Operation type",
    "1-0": "data.id",
    "1-1": "String",
    "1-2": "The order ID to be replaced with the new order.",
    "2-1": "String",
    "2-2": "Internal instrument ID for the instrument. Note that this is not the same as the instrument's name (ETH-30DEC22-1500-P).",
    "3-2": "Ethereum account address, e.g. `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`",
    "3-1": "String",
    "4-2": "This value is true if going long, false if going short.",
    "4-1": "Boolean",
    "5-2": "The amount of contracts bought/sold. This value is represented as a big number string, with 6 decimal places. If there are 10 contracts, it is \"10000000\".",
    "6-2": "The limit price of the order. This value is represented as a big number string, with 6 decimal places. If the price is $10, it is \"10000000\".",
    "6-1": "String",
    "5-1": "String",
    "2-0": "data.instrument",
    "3-0": "data.maker",
    "4-0": "data.isBuy",
    "5-0": "data.amount",
    "6-0": "data.limitPrice",
    "7-0": "data.salt",
    "8-0": "data.signature",
    "8-1": "String",
    "7-1": "String",
    "7-2": "Random integer generated for signature.",
    "8-2": "Signature of the order."
  },
  "cols": 3,
  "rows": 9
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"op\": \"edit_order\",\n  \"data\": {\n    \"id\": \"0x0745da6528732eeaea4d899bba9146831a6c307b3c5a96313884ace481e5f548\",\n    \"instrument\": \"11235\",\n    \"maker\": \"0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13\",\n    \"is_buy\": true,\n    \"amount\": \"10000000\",\n    \"limit_price\": \"12000000\",\n    \"salt\": \"8566044830\",\n    \"signature\": \"0xc673e5c45fdbc8e6d1c7d4cbdd835c075119b0728c4d358a202e93874b47a5205ea94ecc06e16b9c3d15c2bb82fa645e903c7724ff5f50b19ab38c582144a2b21c\"\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]