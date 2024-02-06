# Cert Authority Lab Prep

## This week we will be configuring a Certificate Authority.

### To start, we need to make sure we fully understand the principles behind Certificate Authorities. 

1. Based on what we have learned about CA's,  diagrams/draw/doc/record what you think will be the steps required to set up and use a CA to issue a certificate to a specific web server.

* These do not need to be specific technical steps - rather the high level concepts of how Public Key Infrastructure (PKI) works

* When you have your first pass - check with the instructor for feedback + refinement

* This is something you want to work on & submit days before its due date for feedback + refinement

***

## A bit about CA

Confidentially: contains the Public Key use for encryption

Authentication: Signed by Trusted Certificate Authority

It is a Service that creates and issues certificates

Certificates contain the Public Key plus other public information about a server or user and **must** have a corresponding Private Key that only the server or user should have.

Operating systems and some browsers have certificate store
* Certificate Manager in Windows
* Keychain in OSX
* Firefox has the Mozilla certificate store
* Includes the “Trusted Root Certificates”

## To Create a Certificate 

1. Create the private key

2. Generate the root certificate

3. Generate the CSR (or the private key)

4. Generate the Certificate using the CSR (private key)

5. Testing the generated certificate


## To create a Private CA and use the certificate

1.  Create Private CA

2. Issue server certificate using the Private CA

3. Verify that server certificate (optional)

4. Configure Certificate on the nginx server

5. Verify the working


## Important Sources 

[How to set up Private CA and use the certificates issued by Private CA](https://amod-kadam.medium.com/how-to-set-up-private-ca-and-use-the-certificates-issued-by-private-ca-da55941c51ee)

[Create your own Certificate Authority](https://priyalwalpita.medium.com/create-your-own-certificate-authority-47f49d0ba086)

[Setup Entire PKI Infrastructure and Access web server (HTTPD) via HTTPS (Part 1)](https://medium.com/@prashantkumar69328/setup-entire-pki-infrastructure-and-access-web-server-httpd-via-https-part-1-2c57f9ff60f8)

[How to install Certificate Authority (CA) server and create certificates on a Windows server](https://support.n4l.co.nz/s/article/How-to-install-Certificate-Authority-CA-server-and-create-certificates)

