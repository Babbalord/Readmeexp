---
title: Messaging format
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
[block:api-header]
{
  "title": "Request Format"
}
[/block]
* `op`: Operation type, for example `subscribe`, `unsubscribe`, or `ping` -  see the [list of operations](https://aevo.readme.io/docs/operations-reference)
* `data` (optional): Parameters specific to an operation
* `id` (optional): The request ID, an arbitrary integer passed to link requests with responses

Viewing the status of the connection `status`:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"id\": 1,\n\t\"op\": \"status\"\n}",
      "language": "json"
    }
  ]
}
[/block]
`status` response (gets the authenticated account on the connection and the current list of subscriptions), with the same ID passed in the request:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"id\": 1,\n\t\"data\": {\n\t\t\"account\": \"\",\n\t\t\"subscriptions\": []\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]
Subscribing to channels:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"id\": 2,\n\t\"op\": \"subscribe\",\n\t\"data\": [\"index:ETH\", \"markprice:ETH:OPTION\"]\n}",
      "language": "json",
      "name": null
    }
  ]
}
[/block]
Performing write operations, such as creating an order:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"id\": 3,\n\t\"op\": \"create_order\",\n\t\"data\": {\n  \t\"maker\": \"0xA80163e183Af5E7530d708dbC9080d90Cefc60c7\",\n\t  \"isBuy\": true,\n  \t\"instrument\": \"849\",\n\t  \"limitPrice\": \"5000000\",\n\t  \"amount\": \"10000000\",\n\t  \"salt\": \"37422\",\n\t  \"signature\": \"0x39420dad9b2dfda9f56065e9e78320110899445dd9d09c28e0d288bdc4909a0536638d7da59b3d9fea439112b010870d98c496445dcc989957f003d769cc4d161c\"\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]
---
[block:api-header]
{
  "title": "Response Format"
}
[/block]
* `data`: The JSON payload of the response or the channel message
* `error (optional)`: The error message returned if an error occurred
* `id` (optional): The ID of the corresponding request, if it is provided
* `channel` (optional): The channel for the sent message, only added to the response when there is a response on the channel

Example of a response on the `index:ETH` channel:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"channel\": \"index:ETH\",\n\t\"data\": {\n\t\t\"timestamp\": \"1672972426477520449\",\n\t\t\"price\": \"1251.34\"\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]
Example of a `create_order` response:
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"id\": 3,\n\t\"data\": {\n\t\t\"order_id\": \"0x585c709de8d86e5130041011a9347b32082d84b78f1330be4150e1599feface5\",\n\t\t\"fill_amount\": \"0\",\n\t\t\"avg_price\": \"0\"\n\t}\n}",
      "language": "json"
    }
  ]
}
[/block]
Example of an error response:
[block:code]
{
  "codes": [
    {
      "code": "{\n\t\"id\": 3,\n\t\"error\": \"UNAUTHORIZED\"\n}",
      "language": "json"
    }
  ]
}
[/block]