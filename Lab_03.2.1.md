# TLS Captures and Decode

## Understanding Certificates is very important when working with modern web services.
## Resources:

[Identifying and retrieving TLS/SSL Certificates from a PCAP file using Wireshark.](https://richardatkin.com/post/2022/01/15/Identifying-and-retrieving-certificates-from-a-PCAP-file-using-Wireshark.html)

## 1. Go to a HTTPS site in a browser - click the lock and get the certificate information.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/52e5635a-df54-4c7d-9182-9d20a45f9bb2)

### - In Chrome: Use F12 for Developer Mode and Go To "Security"

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5c221e15-74de-47d4-9007-ad3282e96957)

**What server was the certificate assigned to? Answer**
* This certificate is assigned to Apache.org 

**What is the validity date of the cert? Answer**
* The validity date was issued on Wednesday, December 27, 2023 at 7:17:04 AM. It expires on Tuesday, March 26, 2024, at 8:17:03 AM.

**What is the Certificate Authority for the certificate? Answer**
* The certificate signature value is PKCS #1 SHA-256 with RSA Encryption

**Can you find the public key? Post Screenshot**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cf2bbe77-1e5d-4635-a7e9-a51892e9c211)


## 2. Use Wireshark to capture connections to a HTTPS site
* Looking for tls not http or https
* I also changed to the Champlain Website because the apache.org 

**`Describe the packet exchange` for the HTTPS negotiation - how many packets, what order...**
* First the client reaches out to the server and then the server reaches out to the client. Then the cipher is established and changed before sending application data between each other. 

**Find the `server certificate` in a packet**
* Version 2 is very important since it holds the certificate before it gets encrypted in Version 3

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e8527303-ea1c-4cc4-a25b-c314c67f1cf9)

**Can you find all the information that you found when clicking the lock?**
* Through Wireshark, the certificates show the version type, serial number, signatures, Validites, public key information, and algorithm identifiers. Although it does not display all of the information found when clicking the lock on the page, it does include different options to look through.

**Post details about the certificate:**

Validity Date

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e53d5a40-d836-47c7-909a-53c556562e80)

Certificate Authority (Issuer)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7229daec-d247-4e80-958f-1655c4926506)

Public Key
* The public key is very long, so this is a snip-it of it.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1966df2c-7b7b-4131-86ff-54980c0e5123)
