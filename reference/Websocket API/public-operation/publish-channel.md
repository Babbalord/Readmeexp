---
title: PUBLISH Channels
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Get available channels to subscribe to.</span>
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
<span className="ws-small-font">**REQUEST**</span>

<Table align={["left"]}>
  <thead>
    <tr>
      <th>

      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        * \*id\*\* <span className="ws-data-type ws-small-font">integer</span>
          Request ID, an arbitrary integer to link requests with responses. Eg. `1`
      </td>
    </tr>

    <tr>
      <td>
        * \*op\*\* <span className="ws-data-type ws-small-font">string</span>  <span className="ws-required-tag ws-small-font">required</span>
          Operation code: `channels`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
    "id": 1,
    "op": "channels", 
  }
  ```

</details>
<br />

<span className="ws-small-font">**RESPONSE**</span>

<Table align={["left"]}>
  <thead>
    <tr>
      <th>

      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        * \*id\*\* <span className="ws-data-type ws-small-font">integer</span>
          Response ID, an arbitrary integer to link requests with responses. Eg. `1`
      </td>
    </tr>

    <tr>
      <td>
        * \*data\*\* <span className="ws-data-type ws-small-font">array of strings</span>  <span className="ws-required-tag ws-small-font">required</span>
          Array of available channels to subscribe to. Eg. `orderbook:ETH-27JAN23-1050-P`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
    "id": 1,
    "data": [
      "orderbook:ETH-27JAN23-1050-P",
      "orderbook:ETH-13JAN23-850-P"
    ]
  }
  ```

</details>
<br />