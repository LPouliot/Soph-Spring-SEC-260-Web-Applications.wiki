# Apache - Virtual Host Class Activity

## Virtual Hosts - Allow multiple websites to run on one Apache Server (and use 1 IP address)

## I. Set up Apache for Virtual Hosts

### 1) Start your Rocky

### 2) Take a note of your IP address

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9c59a7c8-44b8-4d7a-aa70-08c55bd3f252)

### 3) Create vhosts webroot (/var/www/vhosts) (as directory)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0a38fa92-613e-4d53-b5b1-40a23840bf2d)

### 4) Create the root for your first Virtual Host site
* Create directory /var/www/vhosts/pouliot.com/html

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4d1f0964-892d-4363-9b3b-7a1c6a44b726)

* Create simple file with "Hello for pouliot.com" as the index.html file in that directory
* * e.g.   /var/www/vhosts/washington.com/html/index.html

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1f7db773-123c-4a79-8c50-d6d5fd576600)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/af1300fb-3ee6-450e-b91a-0e6c140cd7ec)


## 5) Create Apache configuration file for Virtual host.
* Add following content into /etc/httpd/conf.d/pouliot.com.conf file.
* Apache will automatically load all conf files from conf.d directory.
```
<VirtualHost *:80>  (now it's 8008 or 8009) 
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

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/226495ac-a02b-4efd-a025-5f2c57d26588)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/90efb191-15be-440d-967c-0d51a50b9eb8)

## The port has changed look at the new instructions at the bottom

### 6) Restart httpd

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f755dc71-f644-40a3-a759-79359064b817)

## II. Set up Second Virtual Host

### Repeat steps 4-6, but use your First Name instead of your last name

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8b8184c3-3f86-459d-8bb1-8950bbb35bda)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8d9260ad-ca9f-4631-972d-4c75ab2509b7)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d7f2072e-bfdf-4ff8-90cc-a41d34ef9335)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/92eda32c-33c4-48bf-b2e1-99cf026125f4)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/428c4c93-2ee3-42ac-a6ce-454b4d3a9f77)

## The port has changed look at the new instructions at the bottom

## III. Connect to the different sites

### Start your Kali VM

### Editing Host File 

### You can do update the DNS names in the local Hosts file:
* On Kali: Edit the /etc/hosts file
* On Windows: C:\Windows\System32\drivers\etc\hosts
* * Not working- so voided for now

### Add the following at the end - replace X with your server's IP address:
```
192.168.x.x      first-name.com
192.168.x.x      last-name.com
```

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/23d3be1e-8d98-42e8-93fe-9b2359b46d76)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a676bb55-dc8f-4567-8e38-1f2be4f78374)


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

***For lily.com***

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1ebf5e31-0caf-4047-a6c0-e26f2a342876)

***For pouliot.com***

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7938c2c4-c9c6-4b3b-8954-497411160502)


### Next, open Kali's browser and enter the hostnames - you should see your two different files.

### `Submit Screenshots of your webpages loaded and/or successful telnet sessions`

***lily.com webpage***

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e7ea54c1-686b-45f8-913a-19da752276cd)

***pouliot.com webpage***

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fed66f6e-8316-420f-b9af-c664908c5aa2)


### `Submit Screenshots of cat outputs from your successful vhost config files`

***Cat of index.html for lily.com***

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/aaf3d00e-9335-4588-8e2f-f64de5063fc1)


***Cat of index.html for pouliot.com***

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ab73f581-c023-4495-aec9-349426bfa29c)


![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/52c2168e-b1a9-4e4a-b4ea-c1e910751daa)


***

# Since I did this lab before the first one, I need to fix vhosts to work with my personal website since there have been some issues with the ports. The instructions below shows what to do.

## The 2nd screenshot should be the only one I have to do

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a971f5a5-7e65-44c9-af2f-b1bc9414a508)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/939ecf43-2cfd-4086-a971-e0fcca630950)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7d44ae9d-b356-4e70-be4b-d8e3f6d24d0a)













