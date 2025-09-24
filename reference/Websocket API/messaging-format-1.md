---
title: Messaging format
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
## Request Format

* `op`: Operation type, for example `subscribe`, `unsubscribe`, or `ping` -  see the [list of operations](https://aevo.readme.io/docs/operations-reference)
* `data` (optional): Parameters specific to an operation
* `id` (optional): The request ID, an arbitrary integer passed to link requests with responses

Viewing the status of the connection `status`:

```json
{
	"id": 1,
	"op": "status"
}
```

`status` response (gets the authenticated account on the connection and the current list of subscriptions), with the same ID passed in the request:

```json
{
	"id": 1,
	"data": {
		"account": "",
		"subscriptions": []
	}
}
```

Subscribing to channels:

```json
{
	"id": 2,
	"op": "subscribe",
	"data": ["index:ETH", "markprice:ETH:OPTION"]
}
```

Performing write operations, such as creating an order:

```json
{
	"id": 3,
	"op": "create_order",
	"data": {
  	"maker": "0xA80163e183Af5E7530d708dbC9080d90Cefc60c7",
	  "isBuy": true,
  	"instrument": "849",
	  "limitPrice": "5000000",
	  "amount": "10000000",
	  "salt": "37422",
	  "signature": "0x39420dad9b2dfda9f56065e9e78320110899445dd9d09c28e0d288bdc4909a0536638d7da59b3d9fea439112b010870d98c496445dcc989957f003d769cc4d161c"
	}
}
```

***

## Response Format

* `data`: The JSON payload of the response or the channel message
* `error (optional)`: The error message returned if an error occurred
* `id` (optional): The ID of the corresponding request, if it is provided
* `channel` (optional): The channel for the sent message, only added to the response when there is a response on the channel

Example of a response on the `index:ETH` channel:

```json
{
	"channel": "index:ETH",
	"data": {
		"timestamp": "1672972426477520449",
		"price": "1251.34"
	}
}
```

Example of a `create_order` response:

```json
{
  "id": 3,
	"data": {
		"order_id": "0x585c709de8d86e5130041011a9347b32082d84b78f1330be4150e1599feface5",
		"fill_amount": "0",
		"avg_price": "0"
	}
}
```

Example of an error response:

```json
{
	"id": 3,
	"error": "UNAUTHORIZED"
}
```
