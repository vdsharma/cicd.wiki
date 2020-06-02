Extract the certificate form a PFX to a PEM file with this command 

`openssl pkcs12 -in <FILE_NAME>.pfx -clcerts -nokeys -out clientCert.pem `