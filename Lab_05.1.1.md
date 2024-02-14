# Configuring Apache for HTTPS

## For this lab - you will use the certificate file you created to set up HTTPS on your web server.

## Some common items to troubleshoot: syntax, file names, file paths, pass phrases, permissions/access, error messages, /var/logs, [SElinux](https://www.digitalocean.com/community/tutorial_series/an-introduction-to-selinux-on-centos-7)


## I. Setting up Certificate and Key on web server

### 1) On your CentOS Web Server - make sure to copy the files into the following locations:
* **Web Server certificate: /etc/pki/tls/certs**
* **Web server private key: /etc/pki/tls/private**
* `To copy a file in your current directory into another directory:  cp websrv.crt /etc/pki/tls/certs.`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/59669a88-80d4-47c3-bf1d-84c9bd87e129)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/522d8f54-ef76-4459-9f57-02295a946401)


### 2) Install mod-ssl for Apache
* **yum -y install mod_ssl**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7dea8400-68e9-4951-ac99-39db0e083da4)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/61deaa36-fd18-41fd-950f-2664458d552c)


### 3) Update /etc/httpd/conf.d/ssl.conf
* **Find SSLCertificateFile and make sure the path and filename match your certificate file**
* **Find SSLCertificateKeyFile and make sure the path and filename match your key file**
* **Save file**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/df23fdec-f449-41dd-8a1c-76d709bb29b7)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/54f4363b-978f-4906-9ccb-d5ef92d5b624)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1978b55e-bd13-4275-9d36-f53c75a7d6cb)


### 4) Update firewall to allow port 443 - reload firewall
*  `firewall-cmd --permanent --add-port=443/tcp` 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e26d4404-c125-4ab2-8f49-645ac1293a34)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d0c18312-8332-4bb0-b299-a48649ea45af)


### 5) Restart httpd

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f851f2e6-c849-4200-b4d0-cfef3bc02fe9)


### 6) Browse to your server using HTTPS - You should have success
* HTTPS://10.0.17.49

### `Submit` screenshot of a browser loading your server using your HTTPS

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/220037f0-c1e5-4a5a-9e65-1269005c12c7)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6133b43e-60aa-4583-8ca3-7523a97d10ac)


