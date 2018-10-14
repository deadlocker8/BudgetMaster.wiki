# HTTPS

### Step 1: Get a certificate

### Step 2: Create a PKCS12 file containing full chain and private key

`openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out pkcs.p12 -name NAME`

### Step 3: Convert PKCS12 to keystore file

`keytool -importkeystore -destkeystore keystore.jks -srckeystore pkcs.p12 -srcstoretype PKCS12 -alias NAME`

### Step 4: Move keystore file to desired location

### Step 5: Update the server settings.json with path to keystore file and keystore password