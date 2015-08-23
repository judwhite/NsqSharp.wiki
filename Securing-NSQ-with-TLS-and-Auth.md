To generate a new public/private key pair:

`openssl req -x509 -newkey rsa:2048 -keyout privatekey.pem -out cert.pem -days 3650 -nodes`

Tip: Make sure the Common Name is your hostname or FQDN, whichever you'll be using to connect to nsqd.

Create a CSR:

`openssl req -out CSR.csr -key privatekey.pem -new`

To convert a public/private key pair in PEM format to PKCS#12:

`openssl pkcs12 -inkey privatekey.pem -in cert.pem -export -out nsq.pfx`

To allow nsqd to accept TLS upgrade requests:

`nsqd.exe -tls-cert="cert.pem" -tls-key="privatekey.pem"`

To enforce TLS:

`nsqd.exe -tls-cert="cert.pem" -tls-key="privatekey.pem" -tls-required=1`

Note: `-tls-required=1` effectively shuts off the HTTP endpoint.

To listen on HTTPS:

`nsqd.exe -tls-cert="cert.pem" -tls-key="privatekey.pem" -tls-required=1 -https-address=0.0.0.0:4152`

To specify a minimum TLS version:

`nsqd.exe -tls-cert="cert.pem" -tls-key="privatekey.pem" -tls-required=1 -https-address=0.0.0.0:4152 -tls-min-version="tls1.2"`

Note: Clients could specify a -tls-max-version of ssl3.0, however the default in nsqd is tls1.0 unless overridden on the command line. This is probably only important for testing or as a curiosity. SSLv3 is not recommended.

Note for .NET: TLS 1.1 and TLS 1.2 are supported in .NET 4.5 and higher. Running nsqd with `-tls-min-version="tls1.1"` or `-tls-min-version="tls1.2"` will prevent .NET 4.0 and lower applications from being able to connect.

Convert PKSC#12 to PEM:

`openssl pkcs12 -in nsq.pfx -out keystore.pem -nodes`
`openssl pkcs12 -in nsq.pfx -out cert.pem -nodes -nokeys`
`openssl pkcs12 -in nsq.pfx -out privatekey.pem -nodes -nocerts`

Resources:
- https://en.wikipedia.org/wiki/Public-key_cryptography
- https://www.sslshopper.com/article-most-common-openssl-commands.html
- https://jamielinux.com/docs/openssl-certificate-authority
- http://stackoverflow.com/questions/7331666/c-sharp-how-can-i-validate-a-root-ca-cert-certificate-x509-chain
- http://stackoverflow.com/questions/23935820/how-can-i-create-a-p12-file-without-a-private-key