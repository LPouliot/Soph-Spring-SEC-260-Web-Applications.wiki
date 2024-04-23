# Install MySQL on PHP Server

## `Installing MySQL on an Apache PHP Server (LAMP Stack)`

* Make sure you have php installed in your web server (rocky)
* We will add the php-mysql package to your installation:
* yum install php-mysqlnd

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/16edb88f-6d61-45e3-847b-45930b22869e)

***

## `Install MySQL`

Install MariaDB, which is a community-developed fork of MySQL:
* yum install mariadb-server mariadb

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b209cd85-fa0e-4733-8c6a-8aafc8e0c707)

Start the service:
* systemctl start mariadb

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b285447e-3c83-4e52-8c3c-0d0cc9b2750a)

Set MySQL to start on server boot:
* systemctl enable mariadb.service

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/17565071-ddc2-44ad-b1c3-86ede4be6815)

Run this command to finish setting up the installation:
* mysql_secure_installation

You will be asked for the root password. Because you didn't set it earlier, press Enter to set a password now. Remember your password!

Type "Y" to set the root password.

Enter and confirm the new password.

You will be asked more questions as part of the security configuration. It is a best practice to respond "Y" to these system prompts

Restart Apache:
* sudo systemctl restart httpd.service

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/bc649151-7f8b-4ac0-b2a4-a9e2ed9bae32)

***

## `Test PHP processing on Apache`

Create a new PHP file under the /var/www/html directory:
* sudo vi /var/www/html/info.php


When the file opens, type in the following code:
* Save and close the file:
```
<?php
phpinfo();
?>
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c9349add-f376-4ac6-bea1-c1817944109e)

To verify it worked, type this URL in your browser (Kali):
* http://your server's IP address/info.php

***

## `Submit Screenshot of info.php accessed from browser - showing mysqli info. Similar to this:`

Yay it works 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a50d4ad7-378f-40bd-b0a8-a66b225d9b84)

Submission here 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7752b96c-8c1d-4b02-814a-bf5ef2a5c513)


