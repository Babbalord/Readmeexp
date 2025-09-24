---
title: Via UI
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
Aevo App:
* Mainnet: [app.aevo.xyz](https://app.aevo.xyz/)
* Testnet: [testnet.aevo.xyz](https://testnet.aevo.xyz/)

# 1. Add Network To Your Wallet
---
For Aevo Mainnet, you can simply connect to Ethereum Mainnet.

For Aevo Testnet, you need to add **Aevo Testnet Network** to your wallet. If you are using Metamask, you can follow this [guide](https://metamask.zendesk.com/hc/en-us/articles/360043227612-How-to-add-a-custom-network-RPC) to add a new network to your wallet. The network details are as follows:

**Aevo Testnet Network**:
* `ChainID`: 9461
* `RPC`: https://testnet-evmos-l1.constellationchain.xyz/
* `Block Explorer`: https://l1-testnet.constellationexplorer.xyz/


# 2. Enable Trading
--- 
[block:callout]
{
  "type": "info",
  "body": "Make sure that you are connected to the Aevo Testnet Network. You will not be able to enable trading if you are connected to the wrong network.",
  "title": "Note!"
}
[/block]
Go to Aevo App and connect your wallet. The button can be found on the top right-hand corner.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a392f46-connect_wallet_new.png",
        "connect_wallet_new.png",
        688,
        748,
        "#000000"
      ],
      "sizing": "80",
      "caption": ""
    }
  ]
}
[/block]
Connect your wallet using either Metamask, Wallet Connect or Coinbase Wallet.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/04f431c-wallet_select.png",
        "wallet_select.png",
        646,
        758,
        "#000000"
      ],
      "border": false,
      "sizing": "80"
    }
  ]
}
[/block]
Click the `Sign Message` button. Optionally, you can disable `Remember Me` which only generates a temporary session key for trading.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/dd5f0b5-enable_trading.png",
        "enable_trading.png",
        720,
        902,
        "#000000"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
Sign the message from your wallet. Below is an example of how it looks like on Metamask:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/4cef4a7-metamask_popup.png",
        "metamask_popup.png",
        714,
        1174,
        "#000000"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
If you are not able to enable trading, please double check that you are connected to Aevo testnet.

Finally, you will be able to deposit USDC from the network. If you do not have Testnet ETH or USDC, please reach out to the team with your Ethereum address.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f9065b7-deposit_popup.png",
        "deposit_popup.png",
        712,
        880,
        "#000000"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
# 3. Create an API Key
---

Go to:
* Mainnet: https://app.aevo.xyz/settings/api-keys
* Testnet: https://tesnet.aevo.xyz/settings/api-keys

Click on the API key you want to copy. This will automatically add the secret to your clipboard, ready for you to use. Similarly, you can do the same for your API secret.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/96a8590-api_key_new.png",
        "api_key_new.png",
        1046,
        624,
        "#000000"
      ]
    }
  ]
}
[/block]