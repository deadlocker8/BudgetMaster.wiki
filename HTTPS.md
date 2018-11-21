# HTTPS

### Step 1: Get a certificate
You can use official or self-signed certificates.  
For example, a self-signed certificate can be obtained with this command:  
`openssl req -x509 -newkey rsa:4096 -keyout privkey.pem -out fullchain.pem -days 365`

### Step 2: Create a PKCS12 file containing full chain and private key

`openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out pkcs.p12 -name NAME`