---
title: Integrating with Aevo Testnet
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
Aevo's testnet can be accessed at [testnet.aevo.xyz](https://testnet.aevo.xyz/)

The testnet endpoints can be found at:

Testnet REST API: https://api-testnet.aevo.xyz

Public testnet websocket endpoint: wss://ws.aevo.xyz

Authenticated testnet websocket endpoint: wss://ws-auth.aevo.xyz

The Python SDK can be found in https://github.com/aevoxyz/aevo-sdk. Request access if you are not added to the repository.

# 1. Adding the network to your wallet

First, add the Testnet L1 network to the wallet. You can follow this guide for [adding the network into Metamask](https://metamask.zendesk.com/hc/en-us/articles/360043227612-How-to-add-a-custom-network-RPC).

Below are the network details:

Chain ID: 9461
HTTP RPC: [https://testnet-evmos-l1.constellationchain.xyz](https://testnet-evmos-l1.constellationchain.xyz/)
Block Explorer: [https://l1-testnet.constellationexplorer.xyz/](https://l1-testnet.constellationexplorer.xyz/)

---

# 2. Enable Trading for wallet

Go to [Aevo Testnet](https://testnet.aevo.xyz/). If you need a password to access the site, please reach out to the Ribbon team.


Once you have access to the site, connect your wallet. The button can be found on the top right.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/2ca2f08-Screenshot_2022-10-18_at_2.21.49_AM.png",
        "Screenshot 2022-10-18 at 2.21.49 AM.png",
        3280,
        1922,
        "#000000"
      ],
      "sizing": "smart"
    }
  ]
}
[/block]
You are able to connect your wallets such as Metamask, Wallet Connect and Coinbase Wallet.

<img src="https://files.readme.io/ae1b68d-Screenshot_2022-10-18_at_2.21.59_AM.png" alt="Wallet options" width="400"/>
[block:callout]
{
  "type": "info",
  "body": "You will not be able to enable trading if you are connected to the wrong network.",
  "title": "Make sure that you are connected to the Aevo Testnet network"
}
[/block]
Click the 'Sign Message' button. Optionally, you can disable 'Remember Me' which only generates a temporary session key for trading.

<img src="https://files.readme.io/80fc21e-Screenshot_2022-10-18_at_2.22.09_AM.png" alt="Sign message" width="400"/>

Sign the message from your wallet. Below is an example of how it looks like on Metamask:

<img src="https://files.readme.io/80bdaaa-Screenshot_2022-10-18_at_2.22.20_AM.png" alt="Signing message" width="400"/>

If you are not able to enable trading, please double check that you are connected to Aevo testnet.

Finally, you will be able to deposit USDC from the network! If you do not have testnet ETH or USDC, please reach out to the team with your Ethereum address.

<img src="https://files.readme.io/fe8bdfe-Screenshot_2022-10-18_at_2.23.45_AM.png" alt="Deposit USDC" width="400"/>

---

# 3. Getting an API key

First, go to [testnet.aevo.xyz/settings/api-keys](https://testnet.aevo.xyz/settings/api-keys).

<img src="https://files.readme.io/10b6c11-Screenshot_2022-10-18_at_2.38.00_AM.png" alt="API keys" width="800"/>

Next, click on the API key you want to copy. It is added to your clipboard, ready for you to use. This gives you both the API key and the API secret, in the format of `API_KEY:API_SECRET`.

<img src="https://files.readme.io/edab3b6-Screenshot_2022-10-18_at_2.38.06_AM.png" alt="Copy API keys" width="600"/>