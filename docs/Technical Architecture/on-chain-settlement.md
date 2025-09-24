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

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>

      </th>

      <th>
        USDC
      </th>

      <th>
        ETH-030622-2500-C
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Alice
      </td>

      <td>
        1000
      </td>

      <td>
        0
      </td>
    </tr>

    <tr>
      <td>
        Bob
      </td>

      <td>
        1000
      </td>

      <td>
        100
      </td>
    </tr>
  </tbody>
</Table>

**After the trade:**

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>

      </th>

      <th>
        USDC
      </th>

      <th>
        ETH-030622-2500-C
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Alice
      </td>

      <td>
        800
      </td>

      <td>
        100
      </td>
    </tr>

    <tr>
      <td>
        Bob
      </td>

      <td>
        1200
      </td>

      <td>
        0
      </td>
    </tr>
  </tbody>
</Table>
