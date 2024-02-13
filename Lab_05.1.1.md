# Configuring Apache for HTTPS

## For this lab - you will use the certificate file you created to set up HTTPS on your web server.

## Some common items to troubleshoot: syntax, file names, file paths, pass phrases, permissions/access, error messages, /var/logs, [SElinux](https://www.digitalocean.com/community/tutorial_series/an-introduction-to-selinux-on-centos-7)


## I. Setting up Certificate and Key on web server

### 1) On your CentOS Web Server - make sure to copy the files into the following locations:

**Web Server certificate: /etc/pki/tls/certs**

**Web server private key: /etc/pki/tls/private**

### 2) Install mod-ssl for Apache

**yum -y install mod_ssl**

### 3) Update /etc/httpd/conf.d/ssl.conf

**Find SSLCertificateFile and make sure the path and filename match your certificate file**

**Find SSLCertificateKeyFile and make sure the path and filename match your key file**

**Save file**

### 4) Update firewall to allow port 443 - reload firewall

### 5) Restart httpd

### 6) Browse to your server using HTTPS - You should have success

### `Submit` screenshot of a browser loading your server using your HTTPS



