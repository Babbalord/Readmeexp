---
title: SUBCRIBE RFQs
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-sub-tag">SUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Returns matched order details. </span>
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
        * \*op\*\* <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
          Operation code allowed values: `subscribe` `unsubscribe`
      </td>
    </tr>

    <tr>
      <td>
        * \*data\*\* <span class="ws-data-type ws-small-font">array of strings</span> <span class="ws-required-tag ws-small-font">required</span>
          Channel name in the format `rfqs`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
    "op":"subscribe", 
    "data": ["rfqs"]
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
        * \*channel\*\* <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
          Channel name in the format `rfqs`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.</span>**timestamp** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
        Timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.rfqs.</span>**status** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
        RFQ status. E.g. `opened | cancelled | rejected | filled | partial`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.rfqs.</span>**rfq\_block\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
        RFQ Block ID. Eg. `480e01dc0f624888af1c239091d6c805`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.rfqs.instruments.</span>**amount** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
        Amount of contracts. Eg. `10.4`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.rfqs.instruments.</span>**instrument\_id** <span class="ws-data-type ws-small-font">integer</span> <span class="ws-required-tag ws-small-font">required</span>
        Instrument ID
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
      "channel": "rfqs",
      "data": {
          "timestamp": "1691044533856085345",
          "rfqs": [
              {
                  "status": "opened",
                  "rfq_block_id": "480e01dc0f624888af1c239091d6c805",
                  "instruments": [
                      {
                          "amount": "100000000",
                          "instrument_id": 3657
                      }
                  ]
              }
          ]
      }
  }
  ```

</details>
<br />