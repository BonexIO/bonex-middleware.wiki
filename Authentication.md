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
