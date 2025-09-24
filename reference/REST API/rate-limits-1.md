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

## Rate Limits on REST API

When the rate limit is hit on the REST API,

* A 429 HTTP Status is returned.
* `X-RETRY-AFTER` header is returned. This header indicates the number of nanoseconds to wait until you can retry a new request.
* The body of the response will also include the same information.

```json
{
  "error": "RATE_LIMIT_EXCEEDED",
  "retry_after": "4406000000"
}
```

## Rate Limits on Websocket API

All Websocket messages such as `subscribe`, `unsubscribe` and other operations are bound by a rate limit. The only exception is the `ping` message.

When the rate limit is hit, a `RATE_LIMIT_EXCEEDED` message will be sent.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        retry\_after
      </td>

      <td>
        String
      </td>

      <td>
        Duration in nanoseconds to wait until a new message can be sent.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "status": "error",
    "timestamp": "1664338190185908000",
    "error": "RATE_LIMIT_EXCEEDED",
    "data": {
        "retry_after": "4406000000"
    }
}
```

> 📘 Limit on subscriptions
>
> There are no limits on the number of subscriptions on a single connection
