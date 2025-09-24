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
  "channel": "orders"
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
        "open" | "cancelled" | "filled"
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
	"channel": "orders",
	"data": {
		"timestamp": "1673671845685460000",
		"orders": [
			{
				"id": "0xbc39f8c0dd85c0f7059124b2d2c6c2ec87f4a0e748ae21c66e98fbfa1974981e",
				"account_id": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
				"instrument_name": "ETH-14JAN23-1500-P",
				"instrument_id": 8,
				"order_type": "limit",
				"side": "ask",
				"size": "2",
				"price": "1200",
				"filled": "0",
				"created_timestamp": 1673671845684502000
			}
		]
	}
}
```
