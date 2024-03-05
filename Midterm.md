# Assessment 01

## You have the entire class to complete the assessment. Your VCenter VMs are reset and should use the default usernames and passwords:

### username: champuser (kali), root (rocky)

### password: Ch@mpl@1n!22

## Create & submit a doc with precise Answers & Snips showing today's work for the Assessment Challenges. 

## Good luck!

***

## `Challenge 1 - Configure Apache`

### Tip: Read through first, and then do.

### 1) Rocky will be your web server

New IP address for Rocky

```
10.0.17.86
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/3a8c40a0-862e-43ea-9735-57e8b35a4259)


New IP address for Kali

```
10.0.17.96
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d1f2ce56-ebd1-43a3-95b5-13347152794f)


### 2) Install Apache (httpd) and be able to browse to it from your kali web browser:

_Used Labs 1 and 2 for this section_

* Is it on the network? 
* Installed Apache?
* Started Apache?
* Configured firewall?
* Create a file with "<your_name>'s SEC260 Assessment 01" called "index.html", and place in the web home directory. In the interest of time, no need to 
* create a full html document.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/2dd30f65-1850-41ea-a0c2-bac036540748)

## `Submit screenshot of browser (from Kali) successfully showing your web page`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/cd5d937f-b11f-4797-8d93-96cc3e34b28a)


***
***

## `Challenge 2 - Create CA & request Certificate from Web Server`

_Used lab 4 for this section_

### In order to set up HTTPS, you will need a private key and a certificate (with public key) signed by a CA.

### 1) Kali will be your CA. Rocky will be the web server

### 2) Prepare the CA, create its private key, & then certificate
* Organization is "SEC260"

### 3) On the web server, create its private key and CSR using an openssl command
* Make sure to name the CSR output file last_name.csr
* Make sure that when answering the CSR questions, don't forget about the Organization (fill the information thoroughly and match it to your CA )
* Common Name can be your last name

### 4) Use scp to move files between systems

## `Submit screenshot of the web server terminal showing the successfully transfered .crt file`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/df6a028f-7744-4a97-8e8f-be9aa900b391)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ce426d82-ae38-41d3-811b-d90f67f555aa)


***
***

## `Challenge 3 - Configure Apache for HTTPS`

_Used lab 5 for this section_

## 1) Using the private key you created and the signed .crt file, configure Apache to use HTTPS
* Files need to be in the correct folders
* The proper configuration files need to be updated
* Firewall?
* Restart httpd when needed

## `Submit screenshot of a browser showing successful https connection to your server (don't forget to include the URL part of your web browser for me to see the correct server IP address)`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/9b434658-4b74-4594-abd7-971639480fd7)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/04a89320-3ae7-476e-bbbb-d0ecf7b1e400)


***
***

## `Challenge 4 - Only allow HTTPS to your server`

### 1) Configure your server to only accept HTTPS connections
* There are a few ways to do this, so do a little research


## `Submit a short description of what you did and screenshot proof`

### At first I was was using an entire step-by-step instruction for [Use Certbot to Enable HTTPS with Apache on CentOS 7](https://www.linode.com/docs/guides/enabling-https-using-certbot-with-apache-on-centos-7/), as cerbot enables HTTPs. But after a few failed attempts of trying to download certbot, I decided to go a more simple route and change ports Rocky was listening to. 

```
cd /etc/httpd/conf

vi httpd.conf
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/be229cf4-484c-4b74-b8b0-ebaf2c95ea6f)


### From there, have it only listening to port 443, which is a secure port used for HTTPS.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/56594f69-662e-4ae5-a25a-5e0fc2609082)

### Make sure that 443 is in the  firewall, if not, include it and refresh the service 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7bddfc19-b7e2-4ee5-973c-892a2ed0f495)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a2efc446-38f6-4bbd-89de-c88a906ad055)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/97d5d552-6971-49c5-acfb-a198d1eed448)

### After refreshing the firewall, the website should still be up and working with https

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b09a2868-a53f-4e79-8c86-9ca0b8cf11ad)

