# Welcome to the bonex-middleware wiki!

Here you will find latest description and documentation for Bonex Middleware.

This middleware handles automation of token distribution, QR Code transactions creation and redemption.


# Authentication

The middleware should auth user’s requests using the EdDSA signatures.

The request is expected to contain 3 headers:

XPubKey with ED public key

XSignature with a signature

XTonce - a time based nonce

The signature is generated as ED25519_sign(SHA256(Payload))

Where:

ED25519_sign is a signing method using a private key corresponding to a key set in XPubKey

SHA256 - a hash function

Payload is a concatenation of ‘FULL_REQUEST_PATH+POST_BODY+TONCE’ (without adding the + signs)

FULL_REQUEST_PATH is a full request URI

POST_BODY - is unmodified requests body

TONCE is a value of a XTonce header

The XSignature should be validated against the Payload and XPubKey. If the signature is valid — the XPubKey should be set in the Context of the request. Otherwise the request should be rejected with BAD_AUTH error. 

# QR Code Transactions

### Create transaction
bonex-middleware-url/transaction, "POST"
payload is a json in format

```
{
    "pubkey": "",
    "asset_code": "",
    "secret": "",
    "amount": ""
}
```

pubkey is the public key of asset issuer

secret should be random string with at least 10 characters

Returns 200, ok

### Redeem transaction

bonex-middleware-url/redeem, "POST"
payload is a json in format

```
{
    "issuer_pubkey": "",
    "asset_code": "",
    "secret": "",
    "dest_pubkey": ""
}
```

dest_pubkey is the public key of customer who redeems the transaction

All other fields should be stated in QR Code

Returns 200, ok