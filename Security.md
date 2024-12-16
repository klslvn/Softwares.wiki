
# Trivia.
Retina Scan > Iris Scan > Capacitive Fingerprint > Resistive Fingerprint<br>
Fingerprint - hashes to verify the integrity of the certificate<br>
HTTPS 443 - Server send certificate (contains public key), client encrypts the data with public key, server decrypts the data with private key<br>
TLS - encryption of application data<br>
Signature is an encrypted hash made by the private key<br>
Subject name and Issuer name are the same in root CA<br>
Intermediate CA is signed by the private key of the root CA<br>
Cipher suite contains protocol, secure key generation algorithm, data encryption algorithm, hash creation algorithm<br>
Root certificate is not sent as part of server response as these are shipped along OS<br>
Certbot uses ACME protocol

AES - Symmetric Encryption<br>
RSA - Asymmetric Encryption.

MD5 - 128 bit hash<br>
SHA1 - 160 bit hash<br>
SHA256 - 256 bit hash<br>
SHA512 - 512 bit hash