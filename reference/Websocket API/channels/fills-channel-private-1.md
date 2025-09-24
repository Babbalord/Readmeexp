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

## Subscription Parameters

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Property
      </th>

      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        auth.acc
      </td>

      <td style={{ textAlign: "left" }}>
        String
      </td>

      <td style={{ textAlign: "left" }}>
        The account address to subscribe the orders on.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        auth.key
      </td>

      <td style={{ textAlign: "left" }}>
        String
      </td>

      <td style={{ textAlign: "left" }}>
        The API key of the address.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
  "auth": {
    "acc": "INSERT_ACCOUNT",
    "key": "INSERT_KEY"
  },
  "op": "subscribe",
  "channel": "fills"
}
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
        status
      </td>

      <td>
        "ok" | "error"
      </td>

      <td>
        Status of the message. This would return "ok" when the subscription is successful, while returning "error" when the subscription is not successful.
      </td>
    </tr>

    <tr>
      <td>
        timestamp
      </td>

      <td>
        String
      </td>

      <td>
        Unix timestamp when the server sends the message in nanoseconds.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.amount
      </td>

      <td>
        String
      </td>

      <td>
        The quantity of contracts for the order.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.average\_price
      </td>

      <td>
        String
      </td>

      <td>
        Average price of the trade if the order is filled.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.direction
      </td>

      <td>
        "buy" | "sell"
      </td>

      <td>
        The direction of the order. "buy" if long, "sell" if short.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.fill\_amount
      </td>

      <td>
        String
      </td>

      <td>
        Fill amount if the order is filled.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.instrument\_id
      </td>

      <td>
        Integer
      </td>

      <td>
        Instrument ID for the order.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.limit\_price
      </td>

      <td>
        String
      </td>

      <td>
        Limit price of the order.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.maker
      </td>

      <td>
        String
      </td>

      <td>
        Creator of the order.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.order\_id
      </td>

      <td>
        String
      </td>

      <td>
        ID of the order.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.order\_state
      </td>

      <td>
        "open" | "cancelled" | "filled"  "partial\_filled"
      </td>

      <td>
        State of the order.
      </td>
    </tr>

    <tr>
      <td>
        data.orders.order\_type
      </td>

      <td>
        "limit" | "market"
      </td>

      <td>
        Type of the order.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
  "status": "ok",
  "channel": "fills",
  "timestamp": "1663851681115049122",
  "data": {
    "orders": [
      {
        "amount": "10",
        "average_price": "0",
        "direction": "buy",
        "fill_amount": "5",
        "instrument_id": 11235,
        "limit_price": "10",
        "maker": "0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13",
        "order_id": "0x98b2648877c50ac07341e4293afb424a008abdc870f2b8b1bb67f19dd269b982",
        "order_state": "partial_fill",
        "order_type": "limit"
      }
    ]
  }
}
```
