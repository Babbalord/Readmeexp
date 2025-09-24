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
## subscribe

Subscribes the connection to channels. Each identical subscribe request (i.e. same channel and data) is idempotent, and will only be treated as a single subscription.

**Request**:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>op</td>
      <td>"subscribe"</td>
      <td>Operation type</td>
    </tr>
    <tr>
      <td>id</td>
      <td>Integer</td>
      <td>Identifier for the response message</td>
    </tr>
    <tr>
      <td>data</td>
      <td>Array&lt;String&gt;</td>
      <td>An array of channel names. E.g. `["ticker:ETH:OPTION"]`</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{"op": "subscribe", "id": 1, "data": ["ticker:ETH:OPTION"]}
```

**Response**

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>data</td>
      <td>Array&lt;String&gt;</td>
      <td>Returns an array of subscribed channels</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "data": ["ticker:ETH:OPTION"]
}
```

***

## unsubscribe

Unsubscribes from multiple channels. The channels that are unsubscribed are returned.

**Request**:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>op</td>
      <td>"unsubscribe"</td>
      <td>Operation type</td>
    </tr>
    <tr>
      <td>id</td>
      <td>String</td>
      <td>Identifier for the response message</td>
    </tr>
    <tr>
      <td>data</td>
      <td>Array&lt;String&gt;</td>
      <td>An array of channel names. E.g. `["ticker:ETH:OPTION"]`</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{"op": "unsubscribe", "id": 1, "data": ["ticker:ETH:OPTION"]}
```

**Response**

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>data</td>
      <td>Array&lt;String&gt;</td>
      <td>Returns an array of subscribed channels</td>
    </tr>
  </tbody>
</Table>

***

## ping

Performs a ping to test the websocket connection.

**Request**:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>op</td>
      <td>"ping"</td>
      <td>Operation type</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{"op": "ping"}
```

**Response**

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>success</td>
      <td>Boolean</td>
      <td>Status of the ping</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>String</td>
      <td>Unix timestamp when the server sends the message in nanoseconds</td>
    </tr>
    <tr>
      <td>time</td>
      <td>String</td>
      <td>Human readable Unix timestamp when the server sends the message</td>
    </tr>
    <tr>
      <td>latency.engine</td>
      <td>String</td>
      <td>Latency to the matching engine</td>
    </tr>
    <tr>
      <td>latency.risk</td>
      <td>String</td>
      <td>Latency to the risk engine</td>
    </tr>
    <tr>
      <td>latency.sequencer</td>
      <td>String</td>
      <td>Latency to the sequencer</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "data": {
        "success": true,
        "latency": {
            "engine": "10.294796ms",
            "risk": "12.090719ms",
            "sequencer": "4.895549ms"
        },
        "timestamp": "1673430350556698927",
        "time": "2023-01-11T09:45:50.556698927Z"
    }
}
```

***

## channels

Returns the available channels to subscribe to.

**Request**:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>op</td>
      <td>"channels"</td>
      <td>Operation type</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{"op": "channels"}
```

**Response**

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>Property</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>data</td>
      <td>Array&lt;String&gt;</td>
      <td>Array of available channels</td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "data": [
      "orderbook:ETH-27JAN23-1050-P",
      "orderbook:ETH-13JAN23-850-P"
    ]
}
```