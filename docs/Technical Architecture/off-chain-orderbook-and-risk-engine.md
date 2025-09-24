---
title: Off-chain Orderbook and Risk Engine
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
Aevo operates an off-chain order-book where maker and taker orders are posted and matched. Once a maker and taker order gets matched, only then do they get posted on Aevo’s smart contracts, which are deployed on the L2 roll-up.

Before an order is created and posted to the order-book, it is evaluated through the off-chain risk engine. The risk engine checks margin requirements for that account (either Standard Margin or Portfolio Margin) to determine if it has enough margin to create that order. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f3d9414-Screenshot_2022-12-13_at_8.35.37_PM.png",
        "Screenshot 2022-12-13 at 8.35.37 PM.png",
        3116,
        1090,
        "#000000"
      ]
    }
  ]
}
[/block]