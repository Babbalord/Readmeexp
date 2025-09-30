---
title: PUBLISH Cancel RFQ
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
          Operation code: `cancel_rfq`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.</span>**rfq\_block\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
        RFQ block ID. Eg. `3a8daf535a2b4d6db360aa6d717ff6d9`
      </td>
    </tr>
  </tbody>
</Table>

<details>
  <summary>Example</summary>

```json
{
    "id": 1,
    "op": "cancel_rfq",
    "data": {
    		"rfq_block_id": "3a8daf535a2b4d6db360aa6d717ff6d9"
    }
}
```

</details>
<br/>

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
        <span class="ws-small-font">data.</span>**rfq\_block\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>
        RFQ Block ID. Eg. `3a8daf535a2b4d6db360aa6d717ff6d9`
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
        "rfq_block_id": "3a8daf535a2b4d6db360aa6d717ff6d9"
    }
}
```

</details>
<br/>