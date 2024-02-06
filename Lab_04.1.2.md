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

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b6b56ead-09c1-4abe-b781-ea908b9dadb4)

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
* Passphrase - Lily

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cf62ab98-13cc-4e75-bb61-35f174b00df6)

**Describe this step and what the command arguments mean**
* `DO LATER`


## 3) Create your CA certificate

**openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem**

**Fill out the prompts + record your entries**
* pass phrase: Lily

**Make sure to use Joyce310 as organization name, org unit name, and common name when prompted**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2dfb5f8b-8042-4163-bde8-20652a403899)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6fd61795-346b-497d-9a30-ad99b7955d2c)

**Describe this step and what the command arguments mean **
* `DO LATER`


## II. Create the certificate request on your web server
### `(Rocky)`



### 1) Generate a private key for the web server and a certificate request file

**openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr**
* Pem Pass phrase: Lily
* All Pass for this lab - `Lily`

**Make sure your entries here match those from above**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6776e70a-ea53-447d-bb28-155a87241f31)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4b75bb23-02ac-498f-8779-17a74491c12c)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b651af3b-996b-46d0-8f90-e55fec9dc2c3)

**Do not need the 'extra' attributes**

**Make sure to record the password you set for the private key - you will need it for later labs!**
* PASS - Lily

**Describe this step and what the command arguments mean**
* `DO LATER`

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

* Describe this step and what the command arguments mean

* Good measure, do a ls -l and cat the new .crt file for due diligence

Using SCP, transfer the websrv.crt file back to the web server.



## IV. Submit as screenshots with descriptions cat outputs of:

cacert.pem

websrv.key

websrv.crt 


