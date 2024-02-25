# Apache - Virtual Host Class Activity

## Virtual Hosts - Allow multiple websites to run on one Apache Server (and use 1 IP address)

## I. Set up Apache for Virtual Hosts

### 1) Start your Rocky

### 2) Take a note of your IP address

### 3) Create vhosts webroot (/var/www/vhosts) (as directory)

### 4) Create the root for your first Virtual Host site
* Create directory /var/www/vhosts/your-last-name.com/html
* Create simple file with "Hello for your-last-name.com" as the index.html file in that directory
* * e.g.   /var/www/vhosts/washington.com/html/index.html

## 5) Create Apache configuration file for Virtual host.
* Add following content into /etc/httpd/conf.d/your-last-name.com.conf file.
* Apache will automatically load all conf files from conf.d directory.
```
<VirtualHost *:80>
        DocumentRoot "/var/www/vhosts/your-last-name.com/html"
        ServerName lastname.com
        ServerAlias www.lastname.com

        <Directory /var/www/vhosts/lastname.com/html>
                AllowOverride All
                Options Indexes FollowSymLinks
                Require all granted
        </Directory>
</VirtualHost>
```

### 6) Restart httpd


## II. Set up Second Virtual Host

### Repeat steps 4-6, but use your First Name instead of your last name


## III. Connect to the different sites

### Start your Kali VM

### Editing Host File 

### You can do update the DNS names in the local Hosts file:
* On Kali: Edit the /etc/hosts file
* On Windows: C:\Windows\System32\drivers\etc\hosts

### Add the following at the end - replace X with your server's IP address:
```
192.168.x.x      first-name.com
192.168.x.x      last-name.com
```

### Save the file.


### On Kali, Telnet both first & last websites after installing it as needed. 
```
e.g.

> telnet 192.168.3.x 80
GET / HTTP/1.1
Host:lastname.com
(enter)
(enter)
```

### Next, open Kali's browser and enter the hostnames - you should see your two different files.

### `Submit Screenshots of your webpages loaded and/or successful telnet sessions`

### `Submit Screenshots of cat outputs from your successful vhost config files`














