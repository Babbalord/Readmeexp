---
title: Positions Channel (Private)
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
Clients can subscribe to updates to their existing positions with the `positions` channel.

## Subscription Channel

The positions channel can be subscribed with `positions`.

Example:

```json
{"op":"subscribe", "data": ["positions"]}
```

> 📘 Authentication required
>
> The positions channel can only be subscribed if you are authenticated. See [websocket authentication](https://docs.aevo.xyz/reference/websocket-authentication).

***

## Subscription Messages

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
        channel
      </td>

      <td>
        String
      </td>

      <td>
        Channel subscribed, e.g. "positions"
      </td>
    </tr>

    <tr>
      <td>
        data.timestamp
      </td>

      <td>
        String
      </td>

      <td>
        Last updated Unix timestamp, in nanoseconds
      </td>
    </tr>

    <tr>
      <td>
        data.positions.instrument\_id
      </td>

      <td>
        Integer
      </td>

      <td>
        Instrument ID
      </td>
    </tr>

    <tr>
      <td>
        data.tickers.position
      </td>

      <td>
        String
      </td>

      <td>
        Position size. Can be negative.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "channel": "positions",
    "data": {
        "timestamp": "1673439769124222686",
        "positions": {
            "ETH-31MAR23-1350-C": {
                "instrument_id": 165,
                "position": "-5"
            }
        }
    }
}
```
