---
title: Private Operations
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
> 📘 Requires authentication
>
> These operations are only accessible with the use of an API key. Please read the instructions for [how to authenticate for the private Websocket APIs](https://docs.aevo.xyz/docs/websocket-authentication).

## create\_order

Creates a limit order for an instrument.

  **Request**: 

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        op
      </td>

      <td>
        "create\_order"
      </td>

      <td>
        Operation type
      </td>
    </tr>

    <tr>
      <td>
        data.instrument
      </td>

      <td>
        String
      </td>

      <td>
        Internal instrument ID for the instrument. Note that this is not the same as the instrument's name (ETH-30DEC22-1500-P).
      </td>
    </tr>

    <tr>
      <td>
        data.maker
      </td>

      <td>
        String
      </td>

      <td>
        Ethereum account address, e.g. `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`
      </td>
    </tr>

    <tr>
      <td>
        data.isBuy
      </td>

      <td>
        Boolean
      </td>

      <td>
        This value is `true` if going long, `false` if going short.
      </td>
    </tr>

    <tr>
      <td>
        data.amount
      </td>

      <td>
        String
      </td>

      <td>
        The amount of contracts bought/sold. This value is represented as a big number string, with 6 decimal places. If there are 10 contracts, it is "10000000".
      </td>
    </tr>

    <tr>
      <td>
        data.limitPrice
      </td>

      <td>
        String
      </td>

      <td>
        The limit price of the order. This value is represented as a big number string, with 6 decimal places. If the price is $10, it is "10000000".
      </td>
    </tr>

    <tr>
      <td>
        data.salt
      </td>

      <td>
        String
      </td>

      <td>
        Random integer generated for signature.
      </td>
    </tr>

    <tr>
      <td>
        data.signature
      </td>

      <td>
        String
      </td>

      <td>
        Signature of the order.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
  "op": "create_order",
  "data": {
    "instrument": "11235",
    "maker": "0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13",
    "isBuy": true,
    "amount": "10000000",
    "limitPrice": "10000000",
    "salt": "1",
    "signature": "0x8aecd6e002780a08dc623233c4bf26f217d13483bf5d75dba49eb4eda865630631505f3dda0294c4f0b8d6b2357f2c2dc5d3c2106aed6e77e88785a6daf602701b"
  }
}
```

**Response**

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        data.avg\_price
      </td>

      <td>
        String
      </td>

      <td>
        Average price of the trade if the order is filled.
      </td>
    </tr>

    <tr>
      <td>
        data.fill\_amount
      </td>

      <td>
        String
      </td>

      <td>
        Fill amount if the order is filled.
      </td>
    </tr>

    <tr>
      <td>
        data.order\_id
      </td>

      <td>
        String
      </td>

      <td>
        ID of the order.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
	"data": {
		"order_id": "0xa907d8c3037289f5b38c94760c06ae436566e600884d09cbeee2ef2c64b2695d",
		"avg_price": "0",
		"fill_amount": "0",
	}
}
```

***

## cancel\_order

Cancels an order.

**Request**:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        op
      </td>

      <td>
        "cancel\_order"
      </td>

      <td>
        Operation type
      </td>
    </tr>

    <tr>
      <td>
        data.id
      </td>

      <td>
        String
      </td>

      <td>
        Order ID to be cancelled.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
  "op": "cancel_order",
  "data": {
    "id": "0xda651f2d6d2c706b3d2c05ff28fcbd0c6cadae70586b90ac698e5c4b5286cb61"
  }
}
```

**Response**

***

```json
{
	"data": {
		"order_id": "0xda651f2d6d2c706b3d2c05ff28fcbd0c6cadae70586b90ac698e5c4b5286cb61"
	}
}
```

## cancel\_all\_orders

Cancels all open orders that belong to an account.

**Request**:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        op
      </td>

      <td>
        "cancel\_all\_orders"
      </td>

      <td>
        Operation type
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
  "op": "cancel_all_orders"
}
```

**Response**

```json
{
  "data": {
    "success": true
  }
}
```

***

## edit\_order

Edits an existing order.

  **Request**: 

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        op
      </td>

      <td>
        "edit\_order"
      </td>

      <td>
        Operation type
      </td>
    </tr>

    <tr>
      <td>
        data.id
      </td>

      <td>
        String
      </td>

      <td>
        The order ID to be replaced with the new order.
      </td>
    </tr>

    <tr>
      <td>
        data.instrument
      </td>

      <td>
        String
      </td>

      <td>
        Internal instrument ID for the instrument. Note that this is not the same as the instrument's name (ETH-30DEC22-1500-P).
      </td>
    </tr>

    <tr>
      <td>
        data.maker
      </td>

      <td>
        String
      </td>

      <td>
        Ethereum account address, e.g. `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`
      </td>
    </tr>

    <tr>
      <td>
        data.isBuy
      </td>

      <td>
        Boolean
      </td>

      <td>
        This value is true if going long, false if going short.
      </td>
    </tr>

    <tr>
      <td>
        data.amount
      </td>

      <td>
        String
      </td>

      <td>
        The amount of contracts bought/sold. This value is represented as a big number string, with 6 decimal places. If there are 10 contracts, it is "10000000".
      </td>
    </tr>

    <tr>
      <td>
        data.limitPrice
      </td>

      <td>
        String
      </td>

      <td>
        The limit price of the order. This value is represented as a big number string, with 6 decimal places. If the price is $10, it is "10000000".
      </td>
    </tr>

    <tr>
      <td>
        data.salt
      </td>

      <td>
        String
      </td>

      <td>
        Random integer generated for signature.
      </td>
    </tr>

    <tr>
      <td>
        data.signature
      </td>

      <td>
        String
      </td>

      <td>
        Signature of the order.
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
  "op": "edit_order",
  "data": {
    "id": "0x0745da6528732eeaea4d899bba9146831a6c307b3c5a96313884ace481e5f548",
    "instrument": "11235",
    "maker": "0xaaaD4c0fa8287Ca5bCcFf0E71Bf93044De0A3f13",
    "is_buy": true,
    "amount": "10000000",
    "limit_price": "12000000",
    "salt": "8566044830",
    "signature": "0xc673e5c45fdbc8e6d1c7d4cbdd835c075119b0728c4d358a202e93874b47a5205ea94ecc06e16b9c3d15c2bb82fa645e903c7724ff5f50b19ab38c582144a2b21c"
  }
}
```
