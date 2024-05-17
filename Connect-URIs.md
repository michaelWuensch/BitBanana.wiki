Different connect URI have evolved for different projects.
This page gives you an overview over the connect URIs that BitBanana can use.

## lndconnect

[lndconnect](https://github.com/LN-Zap/lndconnect) is a connection string to connect to LND nodes.  

It looks like this:  
`lndconnect://<HOST>:<PORT>?cert=<certificate_encoded_as_base64url>&macaroon=<macaroon_encoded_as_base64url>`

It contains the following information:

- The host and port
- A host certificate  (for secure communication, not needed when tor is used)
- A macaroon file  (permission handling for LND node)

## cln-grpc
cln-grpc is a connection string to connect to Core Lightning nodes via gRPC.  

It looks like this:  
`cln-grpc://<HOST>:</PORT>?clientkey=<clientkeyvalue>&clientCert=<clientcertvalue>&caCert=<cacertvalue>`

It contains the following information:

- The host and port
- A host certificate  (for secure communication, not needed when tor is used)
- A client certificate & key  (to authenticate the client to the host)

## lndhub
lndhub is a connection string to connect to wallets that use the LndHub protocol. LndHub is a multi user setup.  

It looks like this:  
`lndhub://<USERNAME>:<PASSWORD>@<HOST>`

It contains the following information:

- The host (this points to the LndHub instance)
- Username (This identifies the associated wallet)
- Password (The users password)