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




