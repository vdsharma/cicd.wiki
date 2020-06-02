Extract the private key form a PFX to a PEM file with this command
enter the password and passphrase, remember passphrase for next step.

`openssl pkcs12 -in <FILE_NAME>.pfx -nocerts -out clientKeyEncrypted.pem  `

Above step creates key file as encrypted pkcs12 format which is not accepted by the sslcontextbuilder,
so we need to convert it to pkcs8 unencrypted.

`openssl pkcs8 -topk8 -nocrypt -in clientKeyEncrypted.pem -out clientKey.pem `

#delete clientKeyEncrypted.pem 
`rm clientKeyEncrypted.pem `

