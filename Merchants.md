# Handle Merchants

### Create Merchant

bonex-middleware-url/merchant, "POST"
payload is a json in format

```
{
    "title": "",
    "pubkey": "",
    "asset_code": "",
    "logo": ""
}
```

title is the brand name

pubkey is the public key of the merchant

asset_code is short name in Bonex System

logo is the icon to be displayed in the wallet

Returns 200, ok

### Get Merchant

bonex-middleware-url/merchant/{address}, "Get"

where `address` is the public key of asset issuer

response is a json in format

```
{
    "title": "",
    "pubkey": "",
    "asset_code": "",
    "created_at": ""
}
```

title is the brand name of the merchant

pubkey is the public key of the merchant

asset_code is the short name of the merchant in the Bonex System

created_at is the timestamp of merchant registration in the Bonex Middleware

### Get Merchant list

bonex-middleware-url/merchants, "Get"

response is a list of json objects in format

```
[
    {
        "title": "",
        "pubkey": "",
        "asset_code": "",
        "created_at": ""
    },
]
```

title is the brand name of the merchant

pubkey is the public key of the merchant

asset_code is the short name of the merchant in the Bonex System

created_at is the timestamp of merchant registration in the Bonex Middleware

