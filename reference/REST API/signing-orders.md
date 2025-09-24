---
title: Signing Orders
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
To create an order, a message needs to be signed with the same signing key as the registered account.
[block:code]
{
  "codes": [
    {
      "code": "from random import randint\nfrom eip712_structs import EIP712Struct, Address, Uint, Boolean, make_domain\nfrom web3 import Web3\nfrom eth_account import Account\n\n# Generate Salt\nsalt = randint(0, 10**6)\n\n# Limit price and amount is in 6 decimal places\ndecimals = 10**6\nlimit_price = int(100 * decimals)  # Limit price of $100\namount = int(2 * decimals)  # Size of 2 contracts\n\n# instrument_id from /options-chain\ninstrument = 1\n\nclass Order(EIP712Struct):\n    maker = Address()\n    isBuy = Boolean()\n    limitPrice = Uint(256)\n    amount = Uint(256)\n    salt = Uint(256)\n    instrument = Uint(256)\n\norder_struct = Order(maker=\"your_address\", # The wallet's main address\n                    isBuy=True, # True if buy, False if sell\n                    limitPrice=limit_price,\n                    amount=amount,\n                    salt=salt,\n                    instrument=instrument)\n\n# Get bytes\ndomain = make_domain(name=\"Aevo Mainnet\", version=\"1\", chainId=1)\n# Testnet Domain\n# domain = make_domain(name='Aevo Testnet', version='1', chainId=9461)\nsignable_bytes = Web3.keccak(order_struct.signable_bytes(domain=domain))\n\n# Sign with key\nkey = \"your_signing_key\"\nsignature = Account._sign_hash(signable_bytes, key).signature.hex()",
      "language": "python"
    }
  ]
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "// Get signing keys, and sign message\nconst signer = new ethers.Wallet(signingKey);\n\nconst orderMessage = {\n  maker: \"your_wallet_address,\n  isBuy: true,  // true if buy, false if sell\n  instrument: \"ETH-24AUG22-1850-C\",\n  \n  // Limit price is in 6 decimal places. \n  // Eg. $10.00 = \"10000000\"\n  limitPrice: ethers.utils.parseUnits(10, 6).toString(),\n\n  // This is the number of contracts\n  amount: 10,\n\n  // Random number\n  salt: Math.floor(Math.random() * 100000).toString(),\n}\n\n// Get the order signature\nconst orderSignature = await signer._signTypedData(\n  {\n    name: \"Aevo Mainnet\",\n    version: \"1\",\n    chainId: 1,\n  },\n  { \n    Order: [\n      { name: \"maker\", type: \"address\" },\n      { name: \"isBuy\", type: \"bool\" },\n      { name: \"limitPrice\", type: \"uint256\" },\n      { name: \"amount\", type: \"uint256\" },\n      { name: \"salt\", type: \"uint256\" },\n      { name: \"instrument\", type: \"uint256\" },\n    ]\n  },\n  orderMessage\n);",
      "language": "javascript"
    }
  ]
}
[/block]