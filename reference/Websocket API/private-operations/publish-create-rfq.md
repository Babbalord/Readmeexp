---
title: PUBLISH Create RFQ
excerpt: >-
  <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth
  ws-pub-tag">PUB</span> <span
  class="ws-small-font">wss://ws.aevo.xyz</span></div>


  <span class="ws-description"> Create an order. </span>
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
          Operation code: `create_rfq`
      </td>
    </tr>
    <tr>
      <td>
        <span className="ws-small-font">data.rfqs.</span>**instrument** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">required</span>
        Instrument ID number. Eg. `12`
      </td>
    </tr>
    <tr>
      <td>
        <span className="ws-small-font">data.rfqs.</span>**amount** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">required</span>
        Number of contracts. In 6 decimals fixed number. Eg. `1000000`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

  ```json
  {
      "id": 1,
      "op": "create_rfq",
      "data": [
          {
              "instrument_id": 3657,
              "amount": "100000000"
          }
      ]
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
        <span className="ws-small-font">data.</span>**rfq\_block\_id** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">required</span>
        RFQ Block ID. Eg. `480e01dc0f624888af1c239091d6c805`
      </td>
    </tr>
    <tr>
      <td>
        <span className="ws-small-font">data.rfqs.</span>**instrument\_id** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">required</span>
        Instrument ID number. Eg. `12`
      </td>
    </tr>
    <tr>
      <td>
        <span className="ws-small-font">data.rfqs.</span>**amount** <span className="ws-data-type ws-small-font">string</span> <span className="ws-required-tag ws-small-font">required</span>
        Amount of contracts. Eg. `12.23`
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
          "rfq_block_id": "480e01dc0f624888af1c239091d6c805",
          "rfqs": [
              {
                  "amount": "100000000",
                  "instrument_id": 3657
              }
          ]
      }
  }
  ```

</details>
<br />