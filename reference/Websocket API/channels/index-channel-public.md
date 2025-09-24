---
title: Index Channel (Public)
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
Clients can subscribe to index price updates with the `index` channel. Index price updates are sent on every update and are not conflated into intervals.

## Subscription Channel

The orderbook channel can be subscribed with `index:<ASSET>`.

Example:

```json
{"op":"subscribe", "data": ["index:ETH"]}
```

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
        Channel subscribed, e.g. "index:ETH"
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
        Index price update Unix timestamp, in nanoseconds
      </td>
    </tr>

    <tr>
      <td>
        data.price
      </td>

      <td>
        String
      </td>

      <td>
        Index price of the asset
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "channel": "index:ETH",
    "data": {
        "timestamp": "1673438070391698947",
        "price": "1337.16"
    }
}
```
