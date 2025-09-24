---
title: /register
excerpt: >-
  Registers an account's signing key and retrieve new API key.


  ## Generating Signatures

  1. First you need to create a random signer (eg. `const signer =
  ethers.Wallet.createRandom()`), and store its private key somewhere secure


  2. Use the signer to generate an `account_signature`


  ```javascript

  // First we hash the register data

  const registerHash = ethers.utils._TypedDataEncoder.hash(
      {
        name: "Ribbon Exchange",
        version: "1",
        chainId: 1,
      },
      {
        Register: [
          { name: "key", type: "address" },
          { name: "expiry", type: "uint256" },
        ],
      },
      {
        key: await signer.getAddress(),
        expiry: ethers.constants.MaxUint256.toString(),
      }
  );


  // Then we sign the hash

  const res = await promisify(provider.provider.sendAsync)({
    method: "eth_sign",
    params: [account.toLowerCase(), registerHash],
  });


  // This is the account_signature

  const accountSignature = res.result;

  ```


  3. Use the signer to generate a `signing_key_signature`


  ```javascript

  // This is the signing_key_signature

  const signingKeySignature = await signer._signTypedData(
      {
        name: "Ribbon Exchange",
        version: "1",
        chainId: 1,
      },
      {
        SignKey: [{ name: "account", type: "address" }],
      },
      {
        account: your_wallet_address
      }
  );

  ```
api:
  file: aevo-api.json
  operationId: registerAccount
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---