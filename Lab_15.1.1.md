# Install MySQL on PHP Server

## `Installing MySQL on an Apache PHP Server (LAMP Stack)`
* Make sure you have php installed in your web server (rocky)
* We will add the php-mysql package to your installation:
* yum install php-mysqlnd

***

## `Install MySQL`

Install MariaDB, which is a community-developed fork of MySQL:
* yum install mariadb-server mariadb

Start the service:
* systemctl start mariadb

Set MySQL to start on server boot:
* systemctl enable mariadb.service

Run this command to finish setting up the installation:
* mysql_secure_installation

You will be asked for the root password. Because you didn't set it earlier, press Enter to set a password now. Remember your password!

Type "Y" to set the root password.

Enter and confirm the new password.

You will be asked more questions as part of the security configuration. It is a best practice to respond "Y" to these system prompts

Restart Apache:
* sudo systemctl restart httpd.service


***

## `Test PHP processing on Apache`

Create a new PHP file under the /var/www/html directory:
* sudo vim /var/www/html/info.php


When the file opens, type in the following code:
* Save and close the file:
```
<?php
phpinfo();
?>
```

To verify it worked, type this URL in your browser (Kali):
* http://your server's IP address/info.php

***

## `Submit Screenshot of info.php accessed from browser - showing mysqli info. Similar to this:`





