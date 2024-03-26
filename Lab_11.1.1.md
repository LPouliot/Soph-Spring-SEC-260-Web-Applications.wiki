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

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/39938146-af68-4ad6-ac6b-d6daeda5c8cc)



