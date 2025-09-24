---
title: PUBLISH Ping
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Sends a ping to the server.</span>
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
          Operation code: `ping`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
    "id": 1,
    "op": "ping"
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
        True if ping is successful.
      </td>
    </tr>

    <tr>
      <td>
        <span className="ws-small-font">data.</span>**timestamp** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">required</span>
        Timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`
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
        "timestamp": "1673436052887313432"
      }
  }
  ```

</details>
<br />