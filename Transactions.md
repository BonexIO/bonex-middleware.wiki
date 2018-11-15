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