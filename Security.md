# Files and Directories
/etc/letsencrypt/live/DOMAIN directory contains cert.pem, chain.pem, fullchain.pem, privkey.pem<br>
/etc/letsencrypt/renewal directory contains DOMAIN.conf<br>
/etc/cron.d/certbot daemon runs twice a day and takes care of renewal<br>
/var/log/letsencrypt/letsencrypt.log is the log file<br>
/etc/ssl contains DOMAIN.pem and DOMAIN.key

# Tools
Microscanner, Trivy - checks package vulnerability<br>
Sysdig Falco - monitors bad behaviors in the image<br>
AppArmor, SELinux, Seccomp - changes security defaults<br>
Clair - open source project for static analysis of vulnerabilities in containers

# Trivia.
Retina Scan > Iris Scan > Capacitive Fingerprint > Resistive Fingerprint<br>
Fingerprint - hashes to verify the integrity of the certificate<br>
HTTPS 443 - Server send certificate (contains public key), client encrypts the data with public key, server decrypts the data with private key<br>
TLS - encryption of application data<br>
Encryption done before hashing<br>
Signature is an encrypted hash made by the private key<br>
Subject name and Issuer name are the same in root CA<br>
Intermediate CA is signed by the private key of the root CA<br>
Cipher suite contains protocol, secure key generation algorithm, data encryption algorithm, hash creation algorithm<br>
Root certificate is not sent as part of server response as these are shipped along OS<br>
Certbot uses ACME protocol<br>
CSR contains country, state, organization, organization unit, common name (domain), public key<br>
&emsp;Organization - to determine the level of privilege the certificate has<br>
&emsp;&emsp;system:masters - needed for admin cert<br>
cgroup provide limitation on resource usage

AES - Symmetric Encryption - future connections<br>
RSA - Asymmetric Encryption - to securely transfer the keys

MD5 - 128 bit hash<br>
SHA1 - 160 bit hash<br>
SHA256 - 256 bit hash<br>
SHA512 - 512 bit hash

Dirty cow - kernel vulnerability<br>

Authentication - process of identifying an individual<br>
Authorization - giving permissions

CBC - Encryption of the next packet depends on the previous packet<br>
OCSP - to verify the validity of the certificate