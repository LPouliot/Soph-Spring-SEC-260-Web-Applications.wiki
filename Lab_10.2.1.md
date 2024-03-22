# Mod_Security Attack Protection

## `1. Common Attack Type Protection`

Now your web server is ready to protect against common attack types like XSS, SQL Injection, Protocol Violation, etc. as we have installed Core Rule and turned on Rule Engine. 

## **XSS Attack:**

* Open a browser and request a "simulated" bad page from your server with the <script> tag at the end of URL. Such as:
```
http://10.0.17.86/??<script>XSS_Attack</script>
```
* Monitor the modsec_audit.log in the /var/log/httpd folder

As you can see Mod Security blocks this request as it contains <script> tag which is the root of a XSS attack.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c3bfbda0-2cd0-442c-90f2-9e37ec555530)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/6455ccb4-bb61-421d-a507-ff016037bad4)

## **Directory Traversal Attack:**

Directory traversal attacks can create a lot of damage by accessing system related files that should not be available to web users. For example /etc/passwd, .htaccess, etc.

Open a browser and attempt a simulated directory traversal using a URL like the one below.
* Monitor the modsec_audit.log in the /var/log/httpd folder
```
http://server-ip/?../../boot
```
* As you can see Mod Security blocks request as it contains directory traversal.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/14c4760c-c4c1-4004-bcbb-06be8debb450)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b6edc9e8-bb3f-4f09-bd81-4b8be5fc1afc)


## `Telnet web client:`

As we have done the last few weeks, use telnet to the web server and attempt to load the page.
* Had to reinstall telnet again

use <script> in the GET page request parameter.

```
telnet localhost 80
GET /?<script>foo</script> HTTP/1.1
Host: tothemoon
Meaning: Non <script>bar</script>
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/0e459273-f42a-4103-9f44-5a1bfeaa2ca2)


## `Submission`

Screenshot of specific entries of /var/log/httpd/modsec_audit.log showing that Directory Traversal is blocked



Screenshot of specific entries of /var/log/httpd/modsec_audit.log showing that <script> was blocked in the URL.



Screenshot telnet request being blocked

