---
title: Overview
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
[block:api-header]
{
  "title": "Introduction"
}
[/block]
The Websocket API returns streams of events as the market moves. On top of that, it is a persistent connection for API clients to create and cancel orders.

**Mainnet WebSocket URL**: wss://ws.aevo.xyz

**Testnet WebSocket URL**: wss://ws-testnet.aevo.xyz

Both requests and responses use JSON.

---
[block:api-header]
{
  "title": "Connection Lifecycle"
}
[/block]
The lifecycle of a websocket connection is as below:

1. Open a websocket connection to `ws.aevo.xyz`
2. Optionally, authenticate with `{"op": "auth", "data": { "account": "ADDRESS_HERE", "key": "KEY_HERE"}}`
3. Subscribe to a channel with `{"op": "subscribe", "data": ["markprice:ETH:OPTION"]}`
4. The connection will start streaming data from the subscription `{"channel": "markprice:ETH:OPTION", "data": { "timestamp": "1672972123257721242", "prices": [ ... ]}}`
[block:callout]
{
  "type": "info",
  "body": "Each websocket connection has times out after 15 minutes of inactivity. To refresh the connection, perform any operation, such as ping.",
  "title": "Keeping connections alive"
}
[/block]