---
title: Rate Limits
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
Rate limits are applied on a per-account basis. If the API endpoint does not require authentication, rate limits are applied on the IP address instead of the account.
[block:api-header]
{
  "title": "Rate Limits on REST API"
}
[/block]
When the rate limit is hit on the REST API,
* A 429 HTTP Status is returned.
* `X-RETRY-AFTER` header is returned. This header indicates the number of nanoseconds to wait until you can retry a new request.
* The body of the response will also include the same information.
[block:code]
{
  "codes": [
    {
      "code": "{\n  \"error\": \"RATE_LIMIT_EXCEEDED\",\n  \"retry_after\": \"4406000000\"\n}",
      "language": "json"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Rate Limits on Websocket API"
}
[/block]
All Websocket messages such as `subscribe`, `unsubscribe` and other operations are bound by a rate limit. The only exception is the `ping` message.

When the rate limit is hit, a `RATE_LIMIT_EXCEEDED` message will be sent.
[block:parameters]
{
  "data": {
    "h-0": "Property",
    "0-0": "retry_after",
    "h-1": "Type",
    "0-1": "String",
    "0-2": "Duration in nanoseconds to wait until a new message can be sent.",
    "h-2": "Description"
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
      "code": "{\n    \"status\": \"error\",\n    \"timestamp\": \"1664338190185908000\",\n    \"error\": \"RATE_LIMIT_EXCEEDED\",\n    \"data\": {\n        \"retry_after\": \"4406000000\"\n    }\n}",
      "language": "json"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "There are no limits on the number of subscriptions on a single connection",
  "title": "Limit on subscriptions"
}
[/block]