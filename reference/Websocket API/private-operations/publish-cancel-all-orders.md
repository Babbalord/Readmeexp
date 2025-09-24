---
title: PUBLISH Cancel All Orders
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div><span
  class="ws-description"> Cancels all orders.  Optionally, you can specify an
  instrument type to cancel only orders for that instrument type.</span>
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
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
          Operation code: `cancel_all_orders`
      </td>
    </tr>

    <tr>
      <td>
        <span className="ws-small-font">data.</span>**instrument\_type** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">optional</span>
        Instrument Type: e.g. `OPTION` or `PERPETUAL`
      </td>
    </tr>

    <tr>
      <td>
        <span className="ws-small-font">data.</span>**asset** <span className="ws-data-type ws-small-font"> string</span> <span className="ws-required-tag ws-small-font">optional</span>
        Asset: e.g. `ETH`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
    "id": 1,
    "op": "cancel_all_orders",
    "data": {
      "instrument_type": "OPTION",
      "asset": "ETH"
    }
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
        <span className="ws-small-font">data.</span>**success** <span className="ws-data-type ws-small-font">boolean</span> <span className="ws-required-tag ws-small-font">required</span>
        True if cancel is successful.
      </td>
    </tr>

    <tr>
      <td>
        <span className="ws-small-font">data.</span>**order\_ids** <span className="ws-data-type ws-small-font">array of strings</span> <span className="ws-required-tag ws-small-font">required</span>
        Returns a list of order ids that were successfully cancelled.
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
    "id": 1,
    "data": {
      "success": true,
      "orders_ids": [
        "0xc0653e811ee2dd55d5265104a65e08ce31d4570cf46e0cda77555ecd2ce00874",
        "0x2192bb429415e838367e553446574be218091af997c34ccf3fa407ff644c0376"
      ]
    }
  }
  ```

</details>
<br />