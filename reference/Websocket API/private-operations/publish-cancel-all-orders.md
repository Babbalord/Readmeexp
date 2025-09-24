---
title: PUBLISH Cancel All Orders
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Cancel an order. </span>
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
<span class="ws-small-font">**REQUEST**</span>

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
        * \*id\*\* <span class="ws-data-type ws-small-font">integer</span>
          Request ID, an arbitrary integer to link requests with responses. Eg. `1`
      </td>
    </tr>

    <tr>
      <td>
        * \*op\*\* <span class="ws-data-type ws-small-font">string</span>  <span class="ws-required-tag ws-small-font">required</span>
          Operation code: `cancel_all_orders`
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
}
```

</details>
<br />

<span class="ws-small-font">**RESPONSE**</span>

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
        * \*id\*\* <span class="ws-data-type ws-small-font">integer</span>
          Response ID, an arbitrary integer to link requests with responses. Eg. `1`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.</span>**success** <span class="ws-data-type ws-small-font">boolean</span> <span class="ws-required-tag ws-small-font">required</span>
        True if cancel is successful.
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
  }
}
```

</details>
<br />