---
title: Ticker Channel (Public)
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
Clients can subscribe to an instrument's ticker updates with the `ticker` channel. At this point of development, ticker updates are sent on every update and are not conflated into intervals.

## Subscription Channel

The orderbook channel can be subscribed with `ticker:<ASSET>:OPTION`.

Example:

```json
{"op":"subscribe", "data": ["ticker:ETH:OPTION"]}
```

> 📘 Per-instrument ticker subscription support
>
> Currently, we only support per-asset subscription for tickers. Per-instrument tickers are in the works.

***

## Subscription Messages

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
        channel
      </td>

      <td>
        String
      </td>

      <td>
        Channel subscribed, e.g. "ticker:ETH:OPTION"
      </td>
    </tr>

    <tr>
      <td>
        data.timestamp
      </td>

      <td>
        String
      </td>

      <td>
        Last updated Unix timestamp of a ticker, in nanoseconds
      </td>
    </tr>

    <tr>
      <td>
        data.tickers.instrument
      </td>

      <td>
        String
      </td>

      <td>
        Instrument name
      </td>
    </tr>

    <tr>
      <td>
        data.tickers.instrument\_id
      </td>

      <td>
        Integer
      </td>

      <td>
        Instrument ID
      </td>
    </tr>

    <tr>
      <td>
        data.tickers.mark
      </td>

      <td>
        Ticker
      </td>

      <td>
        Ticker object for the mark price
      </td>
    </tr>

    <tr>
      <td>
        data.tickers.bid
      </td>

      <td>
        Ticker
      </td>

      <td>
        Ticker object for the top bid
      </td>
    </tr>

    <tr>
      <td>
        data.tickers.ask
      </td>

      <td>
        Ticker
      </td>

      <td>
        Ticker object for the top ask
      </td>
    </tr>
  </tbody>
</Table>

### Ticker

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
        price
      </td>

      <td>
        String
      </td>

      <td>
        Price
      </td>
    </tr>

    <tr>
      <td>
        size
      </td>

      <td>
        String (Optional)
      </td>

      <td>
        Size of the order. Does not exist for mark price.
      </td>
    </tr>

    <tr>
      <td>
        greeks.iv
      </td>

      <td>
        String
      </td>

      <td>
        Implied volatility of the mark price or price level
      </td>
    </tr>

    <tr>
      <td>
        greeks.delta
      </td>

      <td>
        String
      </td>

      <td>
        Delta of the option at the price
      </td>
    </tr>

    <tr>
      <td>
        greeks.theta
      </td>

      <td>
        String
      </td>

      <td>
        Theta of the option at the price
      </td>
    </tr>

    <tr>
      <td>
        greeks.gamma
      </td>

      <td>
        String
      </td>

      <td>
        Gamma of the option at the price
      </td>
    </tr>

    <tr>
      <td>
        greeks.rho
      </td>

      <td>
        String
      </td>

      <td>
        Rho of the option at the price
      </td>
    </tr>

    <tr>
      <td>
        greeks.vega
      </td>

      <td>
        String
      </td>

      <td>
        Vega of the option at the price
      </td>
    </tr>
  </tbody>
</Table>

Example:

```json
{
    "channel": "ticker:ETH:OPTION",
    "data": {
        "timestamp": "1673436965238291661",
        "tickers": [
            {
                "instrument": "ETH-31MAR23-1350-C",
                "instrument_id": 165,
                "mark": {
                    "price": "140.007862",
                    "greeks": {
                        "delta": "0.540531375408708",
                        "theta": "-0.9224266733203602",
                        "gamma": "0.0010828257944813621",
                        "rho": "1.2586305929021393",
                        "vega": "2.466304065911212",
                        "iv": "0.5898161402416873"
                    }
                },
                "bid": {
                    "price": "2",
                    "greeks": {
                        "delta": "0.2159147503564693",
                        "theta": "-0.03033364841496897",
                        "gamma": "0.017935537671398397",
                        "rho": "0.6193026765188775",
                        "vega": "2.466304065911212",
                        "iv": "0.026280592178461275"
                    },
                    "size": "10"
                },
                "ask": {
                    "price": "10",
                    "greeks": {
                        "delta": "0.3756922766741976",
                        "theta": "-0.09391922572782523",
                        "gamma": "0.009719490995099413",
                        "rho": "1.063503444637495",
                        "vega": "2.466304065911212",
                        "iv": "0.06281820373274899"
                    },
                    "size": "1"
                }
            }
        ]
    }
}
```
