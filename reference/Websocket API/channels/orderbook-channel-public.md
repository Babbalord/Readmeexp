---
title: Orderbook Channel (Public)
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
Clients can subscribe to an instrument's orderbook updates with the `orderbook` channel. At this point of development, orderbook updates are sent on every update and are not conflated into intervals.

## Subscription Channel

The orderbook channel can be subscribed with `orderbook:INSTRUMENT_NAME`.

Example:

```json
{"op":"subscribe", "data": ["orderbook:ETH-31MAR23-1350-C"]}
```

***

## Subscription Messages

### Initial Snapshot

An initial snapshot of the orderbook (all price levels) are sent to the client on subscription.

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
        type
      </td>

      <td>
        "snapshot"
      </td>

      <td>
        The type of orderbook message. This is either "snapshot" or "update" for subsequent orderbook diffs
      </td>
    </tr>

    <tr>
      <td>
        channel
      </td>

      <td>
        String
      </td>

      <td>
        The instrument name. For example, `ETH-31MAR23-1350-C`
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
        Unix timestamp of the last orderbook update in nanoseconds
      </td>
    </tr>

    <tr>
      <td>
        data.instrument
      </td>

      <td>
        String
      </td>

      <td>
        Instrument name
      </td>
    </tr>

    <tr>
      <td>
        data.instrument\_id
      </td>

      <td>
        String
      </td>

      <td>
        Instrument ID
      </td>
    </tr>

    <tr>
      <td>
        data.bids
      </td>

      <td>
        Array\<Price, Size>
      </td>

      <td>
        Array of bid orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`
      </td>
    </tr>

    <tr>
      <td>
        data.asks
      </td>

      <td>
        Array\<Price, Size>
      </td>

      <td>
        Array of ask orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`
      </td>
    </tr>

    <tr>
      <td>
        data.checksum
      </td>

      <td>
        String
      </td>

      <td>
        Checksum of the orderbook. Please see the section below on how checksums are computed
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "channel": "orderbook:ETH-31MAR23-1350-C",
    "data": {
        "timestamp": "1673436052887313432",
        "instrument": "ETH-31MAR23-1350-C",
        "instrument_id": 165,
        "bids": [
            [
                "1",
                "10"
            ]
        ],
        "asks": [
            [
                "10",
                "1"
            ]
        ]
    }
}
```

### Orderbook Diff Updates

For every orderbook update (i.e. a matched trade, a resting order created, an order cancelled), an orderbook diff update is sent out to subscribers of the channel.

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
        type
      </td>

      <td>
        "update"
      </td>

      <td>
        The type of orderbook message. This is either "snapshot" or "update" for subsequent orderbook diffs
      </td>
    </tr>

    <tr>
      <td>
        channel
      </td>

      <td>
        String
      </td>

      <td>
        The instrument name. For example, `ETH-31MAR23-1350-C`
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
        Unix timestamp of the last orderbook update in nanoseconds
      </td>
    </tr>

    <tr>
      <td>
        data.instrument
      </td>

      <td>
        String
      </td>

      <td>
        Instrument name
      </td>
    </tr>

    <tr>
      <td>
        data.instrument\_id
      </td>

      <td>
        String
      </td>

      <td>
        Instrument ID
      </td>
    </tr>

    <tr>
      <td>
        data.bids
      </td>

      <td>
        Array\<Price, Size>
      </td>

      <td>
        Array of bid orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`
      </td>
    </tr>

    <tr>
      <td>
        data.asks
      </td>

      <td>
        Array\<Price, Size>
      </td>

      <td>
        Array of ask orders, aggregated by the price level. Each price level is in the format of `[Price, Size]`
      </td>
    </tr>

    <tr>
      <td>
        data.checksum
      </td>

      <td>
        String
      </td>

      <td>
        Checksum of the orderbook. Please see the section below on how checksums are computed
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "channel": "orderbook:ETH-31MAR23-1350-C",
    "data": {
        "timestamp": "1673436052887313432",
        "instrument": "ETH-31MAR23-1350-C",
        "instrument_id": 165,
        "bids": [
            [
                "1",
                "10"
            ]
        ],
        "asks": [
            [
                "10",
                "1"
            ]
        ]
    }
}
```

> 📘 Update Sizes
>
> In this example, the size of the resting bid at price $10 is updated to 100 contracts. This can be a result of any combination of orders being matched, created, or cancelled.
>
> The size can also be updated to 0, to indicate that the price level is removed from the orderbook.

***

## Orderbook Checksum

Every orderbook message contains a 32-bit integer checksum (represented as a base-10 string). This checksum is used to compare a client's orderbook state versus the matching engine's orderbook state.

Should these checksums differ between client and server, the Websocket client is encouraged to re-subscribe to the channel to fetch the new orderbook snapshot in order to re-build the orderbook state.

**Format:**

The preimage of the checksum is generated by concatenating each order's price and size, sorted by their price levels. Only the **best 100 price levels** are included for purposes of checksumming.

`<best_bid_price>:<best_bid_size>:<best_ask_price>:<best_ask_size>:<second_best_bid_price>:<second_best_bid_size>:...`

For example, the orderbook `{ "bids": ["9", "2"]], "asks": [["10", "1"] }`, would be formatted to:

`9:2:10:1`

> 📘 Formatting Price
>
> Price strings are concatenated as-is. There is no rounding up or down, or zero-padding the number. If the price returned is `5.01`, `5.01` should be concatenated, not `5.010`.

Please see the Python example below for computing an orderbook's checksum:

```python
import zlib

def checksum(bids, asks):
    preimage = ""
    iterations = max(len(bids), len(asks))

    for index in range(min(iterations, 100)):
        if len(bids) > index:
            price, size = bids[index]
            preimage += price + ":" + size + ":"

        if len(asks) > index:
            price, size = asks[index]
            preimage += price + ":" + size + ":"
    
    preimage = preimage[:-1] # strip last colon
    crc = zlib.crc32(preimage.encode("utf8")) & 0xFFFFFFFF
    return crc

print(checksum([["9", "2"]], [["10", "1"]])) # 1226559413
```
