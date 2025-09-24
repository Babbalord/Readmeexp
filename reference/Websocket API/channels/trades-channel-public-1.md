---
title: Trades Channel (Public)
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
Clients can subscribe to an instrument's trades with the `trade` channel. At this point of development, trade updates are sent on every update and are not conflated into intervals.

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
        instrument
      </td>

      <td style={{ textAlign: "left" }}>
        String
      </td>

      <td style={{ textAlign: "left" }}>
        The instrument name. For example, `ETH-30DEC22-1500-C`
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{"op": "subscribe", "channel": "trade", "data": {"instrument": "ETH-30DEC22-1500-C"}}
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
        trade\_id
      </td>

      <td>
        String
      </td>

      <td>
        ID of the trade.
      </td>
    </tr>

    <tr>
      <td>
        instrument\_name
      </td>

      <td>
        String
      </td>

      <td>
        Instrument name.
      </td>
    </tr>

    <tr>
      <td>
        instrument\_id
      </td>

      <td>
        Int
      </td>

      <td>
        The internal ID used to identify the instrument.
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
        The timestamp of the ticker update.
      </td>
    </tr>

    <tr>
      <td>
        price
      </td>

      <td>
        String
      </td>

      <td>
        Average price of the trade.
      </td>
    </tr>

    <tr>
      <td>
        size
      </td>

      <td>
        String
      </td>

      <td>
        The matched trade size.
      </td>
    </tr>

    <tr>
      <td>
        direction
      </td>

      <td>
        "buy" | "sell"
      </td>

      <td>
        The direction of the taker order.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "status": "ok",
    "channel": "trade",
    "timestamp": "1663748118073822949",
    "data": {
        "trade_id": "0x513fd31bd988e0e590c967cf758c5804df34456b30f805bb1fa9eb535c419491",
        "instrument_name": "ETH-30DEC22-1500-C",
        "instrument_id": 10921,
        "timestamp": "1663748118073822949",
        "price": "429.08775",
        "size": "1"
    }
}
```
