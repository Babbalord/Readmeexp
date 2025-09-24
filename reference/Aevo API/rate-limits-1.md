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
---
When the rate limit is hit on the REST API,
* A 429 HTTP Status is returned.
* `X-RETRY-AFTER` header is returned. This header indicates the number of nanoseconds to wait until you can retry a new request.
* The body of the response will also include the same information.

Example:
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
---
While there are no limit on the number of subscriptions, Websocket messages such as `subscribe`, `unsubscribe` and other operations are bound by a rate limit. The only exception is the `ping` message. 

When the rate limit is hit:
* RATE_LIMIT_EXCEEDED` error message will be sent
* The message will contain `retry_after` information, the number of nanoseconds to wait until you can send a new message.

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