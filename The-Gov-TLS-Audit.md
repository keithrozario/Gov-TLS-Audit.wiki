Welcome to the Gov-TLS-Audit wiki!

## What is TLS
TLS (Transport Layer Security), and its predecessor SSL, are the protocols that puts the 's' in 'https'. It allows for clients to authenticate (somewhat!) servers, and for client-server communications to be encrypted using an agreed upon cipher. 

At the heart of TLS is the server certificate. The server certificate consists of the server's Fully-Qualified-Domain-name, and expiry date, and a public key (among other things). The certificate is signed by a certificate authority, that is trusted by the client.

## Why Scan for TLS
TLS is extremely simple to scan for. Generally, websites host their TLS pages on port 443 of the server and will re-direct http requests on port 80 to https.

