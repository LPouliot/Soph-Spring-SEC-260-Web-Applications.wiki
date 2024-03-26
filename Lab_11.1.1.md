# PHP Shell Lab

## `Preparation`

You will have to disable mod_security for this lab. Go to /etc/httpd/conf.d and comment out the following lines in  **mod_security.conf**:

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7504bd7e-e69d-4ec5-9d32-934b10498279)


Changed this back to 1 instead of 20  in **mod_evansive.conf **

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/1f7480b4-9a20-45e6-b81f-e7064dd2e7d7)

Do not forget to restart your web server.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/dc905e92-6df0-49c9-895e-c1d231eca48e)

Make sure that the following url request does not get "Forbidden":

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ab802ba6-38b7-490e-93d1-32e46cf0ddf9)


If you do not currently have PHP installed in your web server (after the reset of the VMs for midterm) install it
* Install PHP with: yum install php php-common php-cli php-curl
* Test PHP: php -v

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/061bdec1-8665-49b3-8df1-a67d31dfb330)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/17297a56-640c-43dc-b876-8997322957a4)


Have a php file successfully being accessed from your web browser to verify installation:
* cd  /var/www/html
* I deleted the index.php file and replaced it with the test.php file

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/24c92fba-d574-44af-be0b-c61e4fd8de21)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/de59e86d-8b90-44a5-bbd7-2e4607671ef2)


## `PHP Shell`

You should already know how to receive GET parameters with PHP from input filtering lab.

In PHP, system() function will run system commands within the ( ) e.g.

Create a PHP file and see if you can execute "cat /etc/passwd" through your php file. Remember - you can't send "spaces" through a URL, so need to use %encoding
* Try other commands
* Used [Lab 03.1.1](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/wiki/Lab_03.1.1) For help!
* The whoami in the PHP is the VARIABLE not the command shown in the Kali screenshot, I named my variable one of the commands used 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/4da8ec6a-55f6-4934-90f9-9f6c2e974b43)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/be6ad53c-0680-4308-af42-076023fb90ff)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/51242a2c-5d3d-4f0b-92f0-b05356988dc2)


## `Deliverable-1 Submit screenshot(s) of browser showing command execution, & successful php syntax of cat /etc/passwd`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/215bf3f3-1cfc-4dd5-8381-5f0b2258c222)


## `PHP Shell by Sending the Function as Parameter`

Scanning tools may look for php files with common functions like system() and exec(). However, it is possible to use GET and POST parameters to send the php functions as well as the system commands. 

Create a web shell that only has the letters GET in the script

HINTS:
* Collect both the php function (e.g. system) and the system command (e.g. /etc/passwd) as two different GET parameters. In other words. The function name 'system' will be passed as a parameter.
* Use "&" to join multiple GET parameters EX: http://www.test.com/test.php?firstname=cyber&lastname=duck
* You are expected to do a bit of research for this.

 
![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5ff0a562-9b6c-4503-a402-473fd3335569)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/320dfd86-11d1-4781-90be-2e5c84c06de6)


## `Deliverable-2 Create a web shell that only has the letters GET in the script.`













