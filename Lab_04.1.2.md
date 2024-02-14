# Certificate Authority Lab- Class Activity

For this lab, you are going to configure a Certificate Authority using OpenSSL.  You will then request a certificate from a separate web server - and use your CA to issue that certificate.

The basic commands are included below.  Pay attention to the file paths as your OS has specific locations it uses by default for [PKILinks to an external site.](https://en.wikipedia.org/wiki/Public_key_infrastructure) related files.

## Outcomes and Submission:

* For each step, should decode the OpenSSL commands and describe the command arguments: 

* Create a functioning CA and issue a certificate for a web server

* * So using 2 VMs total: one a Web Server (make sure it's on default port 80), and another a Cert Authority.

## Tips: Some common items to troubleshoot: syntax, file names, passwords, file paths, access, error messages, logs

***

## I. Create the Certificate Authority

### On the Kali VM -

### 1) File system prep

**Choose a directory (/root/ca) to store all keys and certificates.**
* mkdir /root/ca
* cd /root/ca

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6695e219-b15e-4b90-815e-e408bb430694)

**Create directories "certs", "crl", "newcerts", "private"**
* mkdir certs crl newcerts private

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2d880a4b-95b3-4d9e-9430-2478d6162968)

**touch index.txt   (CA uses this file to keep track of certs)**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4e5d47a6-1605-45c5-ad86-4ad9e55f6159)

**echo 1000 > serial  (used to assign serial #’s to certs)**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d0f29d18-9ee9-4468-ad91-b15dccd9ecc7)

**The default configuration file for openssl in Kali is: /usr/lib/ssl/openssl.cnf**
* nano /usr/lib/ssl/openssl.cnf

BEFORE:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3ee44bf4-7c07-43d8-bf25-c9733d0a0f61)

Change the dir directory under [ CA_default ] to your new locations
Will look like this: dir   = /root/ca

AFTER:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/886e3643-5db0-4613-b4a5-a1cc220a4e06)


### 2) Create your CA's private key - use the filenames as indicated

openssl genrsa -des3 -out private/cakey.pem 2048
* Passphrase - lilypouliot

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cf62ab98-13cc-4e75-bb61-35f174b00df6)

**Describe this step and what the command arguments mean**
* The openssl genrsa -des3 -out private/cakey.pem 2048 command uses OpenSSL to generate an RSA private key with 2048 bits. This also uses the Data Encryption Standard algorithm for more security.  


## 3) Create your CA certificate

**openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem**

**Fill out the prompts + record your entries**
* pass phrase: lilypouliot

**Make sure to use Joyce310 as organization name, org unit name, and common name when prompted**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2dfb5f8b-8042-4163-bde8-20652a403899)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6fd61795-346b-497d-9a30-ad99b7955d2c)

**Describe this step and what the command arguments mean **
* The openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem command generates a self-signed certificate. the -key private/cakey.pem in the command specifies the specific file that is going to be used. 


## II. Create the certificate request on your web server
### `(Rocky)`



### 1) Generate a private key for the web server and a certificate request file

**openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr**
* Pem Pass phrase: lilypouliot
* All Pass for this lab - lilypouliot

**Make sure your entries here match those from above**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6776e70a-ea53-447d-bb28-155a87241f31)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4b75bb23-02ac-498f-8779-17a74491c12c)

**Do not need the 'extra' attributes**

**Make sure to record the password you set for the private key - you will need it for later labs!**
* PASS - lily (no caps) or lilypouliot

**Describe this step and what the command arguments mean**
* The openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr command is used to create a new private key and a certificate with a request to be signed. The private key will be saved in the directory with the file websrv.key. 

### 2) SCP the websrv.csr file to the Certificate Authority (/root/ca) (see [http://www.hypexr.org/linux_scp_help.phpLinks to an external site.](http://www.hypexr.org/linux_scp_help.php) for SCP syntax)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/798ca750-e6c1-48f6-bc20-d1f1d501b3e3)
* `~ is used for home directory`
* AS AN EXAMPLE

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ddaecfda-d916-4099-b3d2-bf531fd3f6f5)

* `.. is used to exit out of one directory instead of multiple`

To move to champuser in the home directory  

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/34ea77c2-0bc5-445e-9822-e13f54a94024)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3ca8ba66-c33c-49cf-a231-12abda50341a)

**Get to the champuser and move the file to root (both in kali)**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e899f546-a629-42ce-98af-6d382140a4be)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1a104034-54e5-4452-9c9d-2f7102194692)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/353440d5-db70-44e6-a48c-1ae6d3b28302)

## III. Sign the certificate on the Certificate Authority
### (Back on Kali)

On the Certificate Authority Server

* openssl ca -out websrv.crt -infiles websrv.csr

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d98a4982-e80f-408c-99bd-1aa805365606)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/32de00f5-43cb-4b95-956d-7b83b5d19108)

* Describe this step and what the command arguments mean
* * The openssl ca -out websrv.crt -infiles websrv.csr command is used to sign the websrv.csr certificate request using OpenSSL CA and then outputting a websrv.crt file with the signed certificate. 

* Good measure, do a ls -l and cat the new .crt file for due diligence

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c2a48047-d67d-4b8f-8a1a-16b4f93deb99)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1e317227-10cd-470c-8f58-5af7c605734d)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/560336d0-a0b4-4aba-a066-6c448b430ea8)

Using SCP, transfer the websrv.crt file back to the web server.
* IP for Rocky - 10.0.17.49

**Added a new user for the file to enter**
* usermod -aG wheel lily (for privileges)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fc6a3699-797d-472f-970e-6355a93fda3a)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/09473387-21e7-4c49-9c18-3d99fb0c15fa)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4b3bd1ae-9783-46cb-ac5e-08983bbd2791)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0368ccac-4faa-4dcc-b53a-52b32cf09be2)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/41795187-2f36-4669-8853-82cb8c87eab9)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b4d3f02d-f4dd-480d-8c33-d342aa518286)

## IV. Submit as screenshots with descriptions cat outputs of:

cacert.pem

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6dc297eb-f771-4d29-8838-5729ffe090a0)

websrv.key

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6ca7ef1f-e783-407d-9716-dda3c54f089f)

websrv.crt 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/683f1a4f-53ef-4fa5-9a0c-152cb797c882)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f0f635e2-a9d4-49a7-beed-45feee51a833)

