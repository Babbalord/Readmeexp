---
title: On-chain Settlement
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
Users’ funds and positions remain on-chain at all time, within the Aevo smart contracts. This means that all flow of funds happen within smart contracts, including option settlements, funding payments, and exchanging of option premium.  

Let us walk through an example. Alice and Bob are trading an ETH call with strike price $2500. Price of ETH-03062022-2500-C is $2 per contract, and Alice buys 100 contracts from Bob.

**Before the trade:** 
[block:parameters]
{
  "data": {
    "h-0": "",
    "0-0": "Alice",
    "0-1": "1000",
    "h-1": "USDC",
    "h-2": "ETH-030622-2500-C",
    "1-0": "Bob",
    "0-2": "0",
    "1-1": "1000",
    "1-2": "100"
  },
  "cols": 3,
  "rows": 2
}
[/block]
**After the trade:**
[block:parameters]
{
  "data": {
    "0-0": "Alice",
    "1-0": "Bob",
    "h-1": "USDC",
    "h-2": "ETH-030622-2500-C",
    "0-1": "800",
    "0-2": "100",
    "1-1": "1200",
    "1-2": "0"
  },
  "cols": 3,
  "rows": 2
}
[/block]