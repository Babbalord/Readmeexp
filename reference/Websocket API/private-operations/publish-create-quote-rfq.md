---
title: PUBLISH Create Quote RFQ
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
        * \*op\*\* <span class="ws-data-type ws-small-font">string</span>  <span class="ws-required-tag ws-small-font">required</span>\
          Operation code: `quote_rfq`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.</span>**rfq\_block\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        RFQ block ID. Eg. `3a8daf535a2b4d6db360aa6d717ff6d9`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**instrument** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Instrument ID number. Eg. `12`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders..</span>**maker** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Account's Ethereum address.. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**is\_buy** <span class="ws-data-type ws-small-font">boolean</span> <span class="ws-required-tag ws-small-font">required</span>\
        True for long order, false for short order. Eg. `12`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**amount** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Number of contracts. In 6 decimals fixed number. Eg. `1000000`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**limit\_price** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Order limit price. In 6 decimals fixed number. Eg. `1000000`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**salt** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        A randomly generated number to guarantee transaction uniqueness. Eg. `12345678`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**timestamp** <span class="ws-data-type ws-small-font">string</span>\
        Timestamp used in order signing in UNIX timestamp in seconds.. Eg. `1680249600`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**signature** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Hash of order payload signature signed by the account.
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**post\_only** <span class="ws-data-type ws-small-font">boolean</span>\
        Flag to indicate that the order is a maker order, or is immediately rejected if it is a taker order.
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**time\_in\_force** <span class="ws-data-type ws-small-font">string</span>\
        Can be set to GTC or IOC (GTC is set by default)
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**mmp** <span class="ws-data-type ws-small-font">boolean</span>\
        Flag to include the order into MMP (false by default)
      </td>
    </tr>
  </tbody>
</Table>

<details>
<summary>Example</summary>

```json
{
    "op": "quote_rfq",
    "id": 1,
    "data": {
        "rfq_block_id": "3a8daf535a2b4d6db360aa6d717ff6d9",
        "orders": [
            {
                "instrument": "11235",
                "maker": "0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13",
                "is_buy": true,
                "amount": "10000000",
                "limit_price": "10000000",
                "salt": "1",
                "signature": "0x8aecd6e002780a08dc623233c4bf26f217d13483bf5d75dba49eb4eda865630631505f3dda0294c4f0b8d6b2357f2c2dc5d3c2106aed6e77e88785a6daf602701b"
            }
        ]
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
        <span class="ws-small-font">data.</span>**rfq\_block\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        RFQ Block ID. Eg. `480e01dc0f624888af1c239091d6c805`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.</span>**quote\_rfq\_block\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Quote ID. Eg. `bec21d340cd64cce8cb9774202ebf962`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**order\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Order ID is the hash of the order payload. Eg. `0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**account** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Account's Ethereum address. Eg. `0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**instrument\_id** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Instrument ID number. Eg. `12`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**instrument\_name** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Instrument name. Eg. `ETH-24DEC22-1250-C`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**instrument\_type** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Type of instrument. Allowed values: `OPTION` `PERPETUAL`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**expiry** <span class="ws-data-type ws-small-font">string</span>\
        Option expiry in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**strike** <span class="ws-data-type ws-small-font">string</span>\
        Option strike price. Eg. `2500`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**option\_type** <span class="ws-data-type ws-small-font">string</span>\
        Type of option contract. Allowed values: `call` `put`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**order\_type** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Order type. Allowed values: `limit` `market`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**order\_status** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Order status. Allowed values: `opened` `cancelled` `partial` `filled`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**side** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Trade side. Allowed values: `buy` `sell`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**amount** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Amount of contracts. Eg. `12.23`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**price** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Price in USD. Eg. `12.23`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**filled** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Amount filled. Eg. `10.4`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**initial\_margin** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Margin required to keep an open order. Eg. `12.23`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**avg\_price** <span class="ws-data-type ws-small-font">string</span>\
        Average execution price in USD. Eg. `12.23`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**created\_timestamp** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Created timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**timestamp** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        Response timestamp in UNIX timestamp in nanoseconds. Eg. `1680249600000000000`
      </td>
    </tr>

    <tr>
      <td>
        <span class="ws-small-font">data.orders.</span>**system\_type** <span class="ws-data-type ws-small-font">string</span> <span class="ws-required-tag ws-small-font">required</span>\
        System type where the order is created. Orders created via websocket will default to `API`.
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
        "rfq_block_id": "3a8daf535a2b4d6db360aa6d717ff6d9",
        "quote_rfq_block_id": "bec21d340cd64cce8cb9774202ebf962",
        "orders": [
            {
                "order_id": "0x4c43e0ab72a4edb72dfe4b129148899815d816837b9a7e22d964b884834639f8",
                "account": "0xE9b3a48d15BE316A8e34FAd53fFDFDddf0C3D24b",
                "instrument_id": "12",
                "instrument_name": "ETH-30JUN23-1600-C",
                "instrument_type": "OPTION",
                "option_type": "put",
                "expiry": "1680249600000000000",
                "strike": "2500",
                "order_type": "limit",
                "order_status": "filled",
                "side": "buy",
                "amount": "12.23",
                "price": "12.34",
                "filled": "12.23",
                "initial_margin": "12.23",
                "avg_price":"12.23",
                "created_timestamp": "1680249600000000000",
                "timestamp": "1680249600000000000",
                "system_type": "API"
            }
        ]
    }
}
```

</details>
<br/>