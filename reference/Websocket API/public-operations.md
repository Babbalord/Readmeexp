---
title: Public Operations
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
  "title": "subscribe"
}
[/block]
Subscribes the connection to channels. Each identical subscribe request (i.e. same channel and data) is idempotent, and will only be treated as a single subscription.

  **Request**: 
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"subscribe\"",
    "0-2": "Operation type",
    "1-0": "id",
    "1-1": "Integer",
    "1-2": "Identifier for the response message",
    "2-0": "data",
    "2-1": "Array<String>",
    "2-2": "An array of channel names. E.g. `[\"ticker:ETH:OPTION\"]`"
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
      "code": "{\"op\": \"subscribe\", \"id\": 1, \"data\": [\"ticker:ETH:OPTION\"]}",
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
    "0-0": "data",
    "0-1": "Array<String>",
    "0-2": "Returns an array of subscribed channels"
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
      "code": "{\n    \"data\": [\"ticker:ETH:OPTION\"]\n}",
      "language": "json"
    }
  ]
}
[/block]
---
[block:api-header]
{
  "title": "unsubscribe"
}
[/block]
Unsubscribes from multiple channels. The channels that are unsubscribed are returned.

**Request**:
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"unsubscribe\"",
    "0-2": "Operation type",
    "1-0": "id",
    "1-1": "String",
    "1-2": "Identifier for the response message",
    "2-2": "An array of channel names. E.g. `[\"ticker:ETH:OPTION\"]`",
    "2-0": "data",
    "2-1": "Array<String>"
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
      "code": "{\"op\": \"unsubscribe\", \"id\": 1, \"data\": [\"ticker:ETH:OPTION\"]}",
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
    "0-0": "data",
    "0-1": "Array<String>",
    "0-2": "Returns an array of subscribed channels"
  },
  "cols": 3,
  "rows": 1
}
[/block]

---
[block:api-header]
{
  "title": "ping"
}
[/block]
Performs a ping to test the websocket connection.

  **Request**: 
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"ping\"",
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
      "code": "{\"op\": \"ping\"}",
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
    "0-0": "success",
    "0-2": "Status of the ping",
    "0-1": "Boolean",
    "1-2": "Unix timestamp when the server sends the message in nanoseconds",
    "1-0": "timestamp",
    "1-1": "String",
    "3-0": "latency.engine",
    "3-1": "String",
    "3-2": "Latency to the matching engine",
    "2-0": "time",
    "2-1": "String",
    "2-2": "Human readable Unix timestamp when the server sends the message",
    "4-0": "latency.risk",
    "4-1": "String",
    "4-2": "Latency to the risk engine",
    "5-0": "latency.sequencer",
    "5-1": "String",
    "5-2": "Latency to the sequencer"
  },
  "cols": 3,
  "rows": 6
}
[/block]
Example:
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"data\": {\n        \"success\": true,\n        \"latency\": {\n            \"engine\": \"10.294796ms\",\n            \"risk\": \"12.090719ms\",\n            \"sequencer\": \"4.895549ms\"\n        },\n        \"timestamp\": \"1673430350556698927\",\n        \"time\": \"2023-01-11T09:45:50.556698927Z\"\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]


---
[block:api-header]
{
  "title": "channels"
}
[/block]
Returns the available channels to subscribe to.

  **Request**: 
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "op",
    "0-1": "\"channels\"",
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
      "code": "{\"op\": \"channels\"}",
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
    "0-0": "data",
    "0-2": "Array of available channels",
    "0-1": "Array<String>"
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
      "code": "{\n    \"data\": [\n      \"orderbook:ETH-27JAN23-1050-P\",\n      \"orderbook:ETH-13JAN23-850-P\"\n    ]\n}",
      "language": "json"
    }
  ]
}
[/block]