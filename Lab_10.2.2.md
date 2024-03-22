# Apache Mod_Evasive Lab

# `Pre-Lab Work`

If you have not done so already- Remove the "123 Testing Page" from your web server
* Edit the file name: /etc/httpd/conf.d/welcome.conf
* Make sure that you have a file called index.html in /var/www/html
* Restart httpd
* Make sure that you can access your web server

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c42b7fb4-1c54-49e7-bc46-62ead472085d)


## `Introduction`

The mod_evasive Apache module, formerly known as mod_dosevasive, helps protect against DoS, DDoS (Distributed Denial of Service), and brute force attacks on the Apache web server. It can provide evasive action during attacks and report abuses via email and syslog facilities. The module works by creating an internal dynamic table of IP addresses and URIs as well as denying any single IP address from any of the following:
* Requesting the same page more than a few times per second

* Making more than 50 concurrent requests on the same child per second

* Making any requests while temporarily blocklisted
If any of the above conditions are met, a 403 response is sent and the IP address is logged. Optionally, an email notification can be sent to the server owner or a system command can be run to block the IP address.


## `Step 1 — Installing mod_evasive`

In this section, we will be installing the packages required for mod_evasive to function and finally install mod_evasive.

First, we need to install the EPEL (Extra Packages for Enterprise Linux). EPEL is a Fedora Special Interest Group that creates, maintains, and manages a high quality set of open source add-on software packages for Enterprise Linux. Run the following command to install and enable the EPEL raven repository on your server:

```
sudo dnf install https://pkgs.dyn.su/el8/base/x86_64/raven-release-1.0-1.el8.noarch.rpm 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/2515bad1-b54b-4706-a8ac-e3aadb420f14)

Now we are ready for the mod_evasive module. Run the following command to enable it:

```
sudo dnf --enablerepo=raven-extras install mod_evasive 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/8d895642-e05b-4f92-9b34-403ae81e8faa)


## `Step 2 — Verifying the Installation`

Now that mod_evasive is installed, let's verify that the configuration file has been installed and that the module is being loaded.

During installation, the mod_evasive configuration file /etc/httpd/conf.d/mod_evasive.conf was added. To verify this run:

```
ls -al /etc/httpd/conf.d/mod_evasive.conf 
```

Output should look similar to:

```
-rw-r--r-- 1 root root 3473 Jul 21 01:41 /etc/httpd/conf.d/mod_evasive.conf 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/bf62c7d9-c912-49b2-9b52-25cae8dbf56b)


By default, the following LoadModule line will be added to the top of configuration file mod_evasive.conf. Open the file and add the line if it is not already present. This line tells the Apache web server to load and use the mod_evasive module.

View /etc/httpd/conf.d/mod_evasive.conf and look for the following as the top line

The line should read as follows:

```
LoadModule evasive20_module modules/mod_evasive24.so 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/8a049d69-7531-47f0-bf23-3fdfc4f2e373)


Let us list the modules loaded for the Apache web server and look for mod_evasive:

```
sudo  httpd -M | grep evasive 
```

The output should show:

```
evasive20_module (shared) 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a7391bb2-3b4e-4d22-b120-5a4a7bd508c1)


## `Step 3 — Testing mod_evasive`

**Restart httpd to make sure the module is active**

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/111325e0-7c24-45d7-b9bb-86d976ed6a8c)

Let us do a short test to see if the module is working correctly. We will be using a perl script test.pl written by mod_evasive developers. To execute the script, we need to first install perl package on the server using:

```
yum install -y perl 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/28151288-b912-483e-b102-73f00be86e43)

The test script is installed with mod_evasive at the following location:

```
/usr/share/doc/mod_evasive/test.pl 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/93a469b3-b160-46f3-bde3-5f3e2d15e121)

By default, the test script requests the same page from your Apache web server 100 times in a row to trigger mod_evasive. You can review the script:

```
more /usr/share/doc/mod_evasive/test.pl 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/244f87ec-0f01-48ed-a384-61a2c1b679a3)


To execute the script, run:

```
perl /usr/share/doc/mod_evasive/test.pl 
```

You should see output similar to:

```
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
```

**NOTE:** If you are receiving 400 Bad Requests - that may be because the Apache server is expecting a host header.  The test.pl script may have an issue on some versions of Apache due to Carriage Return/New line syntax.  Changing “/n/n” in script to “/r/n/r/n” should fix it. Can also update to HTTP/1.1 by adding Host Header to HTTP request in script “...HTTP/1.1\r\nHost:test.co\r\n\r\n”

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5ad0e72a-84ad-4048-a05d-7d4fe8907efe)

### Submit: Screenshot of the 403 responses

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f6efdc3a-22ed-40b6-af4a-5a96554b5e45)


## `Step 4 — Customizing mod_evasive`

Now that the installation is complete and verified, let us look into the configuration of the module. mod_evasive can be easily customized through the mod_evasive.conf configuration file. We will discuss some of the configuration parameters in this tutorial. Please refer to the configuration file for information on all the parameters — it contains a description of each parameter.

Settings found in /etc/httpd/conf.d/mod_evasive.conf

**DOSPageCount:**

DOSPageCount sets a threshold of how many times a client IP can load a single page during the DOSPageInterval.

The default page count is 2

- Change the DOSPageInterval from 1 second to 20 seconds. This means that reloading the page more than twice in 20 seconds will blacklist the IP.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/97ec8a21-620c-4594-9f03-4a43a53d18d0)

- Restart httpd

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/65250a19-edfc-4a8a-b449-4fbc92f11442)

- From your workstation, refresh your page multiple times.  You should receive a Forbidden (403) after 2 reloads.

- It will only Blacklist your IP for 10 seconds (the DOSBlockingPeriod)

### Submit a screenshot of the 403 message from Google Chrome Developer Mode (F12)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b421dfcd-4816-447e-94c8-b6581c8e38dc)


## `Submit:`

Screenshot of the 403 responses

A screenshot of your mod_evasive.conf file

Evidence ( Chrome Developer ) showing that your IP was blocked