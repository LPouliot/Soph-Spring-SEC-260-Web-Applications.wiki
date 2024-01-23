# HTTPD-Change Port

### As we have seen, by default Apache (HTTPD) server listens on Port 80. However, a lot of web applications may change the default port so it is important to be familiar with:
* Changing the port in the Apache Configuration
* How clients handle non-default ports in the URI

### Using your simple CentOS web server, configure the following:

### Using the Rocky VM

1. Set up Apache to listen on port 8008. Use your online searching skills to find the exact config change needed. 
* [How to Change Port of Apache Webserver](https://monovm.com/blog/changing-the-apache-port-in-centos/)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b62b2e8f-baf3-4c95-8ffa-75dea6c2d91b)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5f90fd15-4b4e-4144-b553-09eb84a0247a)

Ctrl X > Y > Then enter to save to the same file 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/87eef428-a520-43c3-9540-e9b8d36f6b11) 

2. Once you make the change, restart Apache (systemctl restart httpd). Are you able to load the page from a browser on your host machine? Why does it fail?
* IP - 10.0.17.49
* The site cannot be reached and refused to connect because of the firewall 

3. Update firewall to allow port 8008 (firewall-cmd is the command - figure out how to add TCP 8008). Don't forget to reload the firewall config after changes.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/57c612b6-6542-44b5-90a3-c33dba6f0019)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/12063cd0-7523-4387-873f-975fa5b32a69)

See there is only one port on the firewall, this needs to be changed 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/56ea167d-f78b-4757-b407-e0468db2ee51)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6e1b38bb-54e4-48de-b662-cb2e3eba4996)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9e17d3d6-bf90-4821-8e9c-d0db4e478351)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e8bdb9de-ca99-4e3c-8862-fb047d4446b7)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9c26442c-a3a0-471c-87db-368d9261e3c9)

4. Submit a Screenshot of your site running on port 8008.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/441cc534-9392-4b8c-936d-a513d69179ac)

