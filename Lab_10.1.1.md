# Apache Mod_Security-Configuration-Class Activity 1

## `I. Mod_Security Lab 1`

Mod Security is an open-source Web Application Firewall that integrates with Apache. It comes as a module which has to be compiled and installed. In order to provide protection to generic web applications, the Core Rules use the following techniques:

* HTTP Protection – detects violations of the HTTP protocol and a locally defined usage policy
* Real-time Blacklist Lookups – utilizes 3rd Party IP Reputation
* Web-based Malware Detection – identifies malicious web content by check against the Google Safe Browsing API.
* HTTP Denial of Service Protections – defends against HTTP Flooding and Slow HTTP DoS Attacks.
* Common Web Attacks Protection – detects common web application attacks
* Automation Detection – Detects bots, crawlers, scanners and other recognizable malicious activity
* Integration with AV Scanning for File Uploads – detects malicious files uploaded through the web application.
* Tracking Sensitive Data – Tracks Credit Card usage and blocks leakages.
* Trojan Protection – Detects access to Trojans horses.
* Identification of Application Defects – alerts on application misconfigurations.
* Error Detection and Hiding – Disguises error messages sent by the server.

***

## `Pre-Lab Work:`

Launch Rocky VM 
* Make sure you have apache installed and running without errors.


Create an index.html file in /var/www/html if one does not already exist (any html page would do. You can simply print Hello World)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/9123ae02-e8fe-4739-aa4a-1793001ea5a6)


To compare with later results, try the following simulated URLs attacks (read: not real) to your server from a browser and record what happens (for instance: server does not take any action and displays the page, server does not display the page etc.):
* 

```
http://server-IP/?../../boot

http://server_ip??<script>XSS Attack</script>
```




**Disable the Apache "Testing 123" sample page**

It is good practice to disable sample web pages on web servers.  The Apache sample page is loaded by the welcome.conf file.  To disable:
* Rename /etc/httpd/conf.d/welcome.conf to something that does not end in "conf" so that Apache does not load it.
* You can name it to anything else. If creativity is not peaking right now, you can rename it to /etc/httpd/conf.d/backUpOfWelcome