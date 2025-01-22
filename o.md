# ohai
To display system information in JSON, part of the chef client<br>
RESOURCE - to pull information about resources such as ip address, hostname, memory<br>
RESOURCE/SUB_RESOURCE - to pull information about a field within the resource
# openssl
genrsa - to generate an RSA private key<br>
&emsp;N - of N bits, 2048 bits by default<br>
-aes256 - to encrypt the private key<br>
-out FILE - to store the private/public key into a file<br>
rand - to create a secret key<br>
&emsp;-base64<br>
&emsp;N<br>
rsa<br>
&emsp;-in FILE - input private key file<br>
&emsp;-outform PEM<br>
&emsp;-pubout - to generate a public key<br>
req<br>
&emsp;-x509<br>
&emsp;-new - to generate CSR<br>
&emsp;-newkey rsa:N - to generate a private key of N length<br>
&emsp;-keyout KEY - to copy the private key to a separate file<br>
&emsp;-out CERT - to generate CSR / certificate<br>
&emsp;-days N - Validity of certificate<br>
&emsp;-nodes - to generate an unencrypted private key<br>
&emsp;-subj “/C=COUNTRY/ST=STATE/O=ORGANIZATION/CN=NAME”<br>
&emsp;-config FILE - to pass additional information<br>
x509<br>
&emsp;-in CERT - to consider the certificate file as an input<br>
&emsp;-text - to generate text output<br>
&emsp;-req - to sign a CSR<br>
&emsp;-signkey KEY #for a self-signed certificate<br>
&emsp;-CA CERT<br>
&emsp;-CAkey KEY<br>
&emsp;-out CERT<br>
&emsp;-noout