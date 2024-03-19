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

* Identification of Application Defects – alerts on application misconfiguration.

* Error Detection and Hiding – Disguises error messages sent by the server.

***

## `Pre-Lab Work:`

Launch Rocky VM 
* Make sure you have apache installed and running without errors.


Create an index.html file in /var/www/html if one does not already exist (any html page would do. You can simply print Hello World)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/9123ae02-e8fe-4739-aa4a-1793001ea5a6)


To compare with later results, try the following simulated URLs attacks (read: not real) to your server from a browser and record what happens (for instance: server does not take any action and displays the page, server does not display the page etc.):
* Ip Addr - 10.0.17.86

```
http://server-IP/?../../boot

http://server_ip??<script>XSS Attack</script>
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d5d390a7-4c4f-444b-9cf6-824d21a75aa2)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a40bb308-cb78-499d-9828-b1a72d9696ba)



**Disable the Apache "Testing 123" sample page**

It is good practice to disable sample web pages on web servers.  The Apache sample page is loaded by the welcome.conf file.  To disable:
* Rename /etc/httpd/conf.d/welcome.conf to something that does not end in "conf" so that Apache does not load it.
* You can name it to anything else. If creativity is not peaking right now, you can rename it to /etc/httpd/conf.d/backUpOfWelcome
* mv command to rename 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d9bee019-d87c-415c-abec-50f84c503be8)


## `Download & Installation`


Install ModSecurity package
* This will install the mod_security on your server. Now we need to configure it on our server.

```
[root@server1 yum.repos.d]# yum install mod_security -y
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/acd4e0e8-8da1-4c52-a462-0d7837383883)

## `Check and confirm the integration of the module into Apache`

Check for the configuration file generated with the default set of rules. The configuration file will be located inside the Apache custom modules folder "/etc/httpd/conf.d/mod_security.conf".

```
[root@server1 conf.d]# pwd
/etc/httpd/conf.d

[root@server1 conf.d]# ll mod_security.conf
-rw-r--r-- 1 root root 2139 Jun 10 2014 mod_security.conf

[root@server1 conf.d]# httpd -M | grep security
security2_module (shared)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f19200ea-8cb7-458e-afa5-7bcfea5ebcce)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a55392af-a0ae-436f-b79d-d961dcf411c9)


Now restart the Apache and verify whether the Mod_security module is loaded on restart in the Apache logs.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/2ce3c748-a06a-43ad-80d4-1607065b81ce)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/35ab45ff-c72f-447c-b411-03a7695fec49)

* Might need "tail -n 15" etc, if the log you are looking for did not make it to last 10.

* From the logs, you can identify the ModSecurity version loaded and other details.

```
[root@server1 conf.d]# tail /etc/httpd/logs/error_log

Mon Apr 18 06:24:35.170359 2016] [suexec:notice] [pid 2819] AH01232: suEXEC mechanism enabled (wrapper: /usr/sbin/suexec)
[Mon Apr 18 06:24:35.170461 2016] [:notice] [pid 2819] ModSecurity for Apache/2.7.3 (http://www.modsecurity.org/) configured.
[Mon Apr 18 06:24:35.170469 2016] [:notice] [pid 2819] ModSecurity: APR compiled version="1.4.8"; loaded version="1.4.8"
[Mon Apr 18 06:24:35.170476 2016] [:notice] [pid 2819] ModSecurity: PCRE compiled version="8.32 "; loaded version="8.32 2012-11-30"
[Mon Apr 18 06:24:35.170483 2016] [:notice] [pid 2819] ModSecurity: LUA compiled version="Lua 5.1"
[Mon Apr 18 06:24:35.170488 2016] [:notice] [pid 2819] ModSecurity: LIBXML compiled version="2.9.1"
[Mon Apr 18 06:24:35.451568 2016] [auth_digest:notice] [pid 2819] AH01757: generating secret for digest authentication ...
[Mon Apr 18 06:24:35.452305 2016] [lbmethod_heartbeat:notice] [pid 2819] AH02282: No slotmem from mod_heartmonitor
[Mon Apr 18 06:24:35.501101 2016] [mpm_prefork:notice] [pid 2819] AH00163: Apache/2.4
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/abec0480-4c79-48e1-a378-2361482a431f)


## `Reviewing Configuration and Log Files`

The ModSecurity configuration file contains the include path for the rules which we can add for customization and also identify the log file path for further analysis.

Inspect /etc/httpd/conf.d/mod_security.conf and look for the following and then verify that the activated_rules folder was created:
* vi into the config file

```
# ModSecurity Core Rules Set configuration
IncludeOptional modsecurity.d/*.conf
IncludeOptional modsecurity.d/activated_rules/*.conf
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/067f36d9-031e-44cd-a931-d36c46d14c04)


```
[root@server1 modsecurity.d]# pwd
/etc/httpd/modsecurity.d
[root@server1 modsecurity.d]# ll
total 4
drwxr-xr-x 2 root root 4096 Jun 10 2014 activated_rules
```

As above, the rules will be loaded from the activated_rules folder

And we can also verify that the log file was created at /var/log/httpd/modsec_audit.log

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7f149eba-7426-4389-a7bf-5967cc618798)


## `Core Ruleset Configuration`

We can get the custom rule sets from the official repo. These rule sets are automatically symlinked to the activated rules and are made effective on install by default.

```
root@server1 conf.d]# yum -y install mod_security_crs 
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ef731906-4032-4799-a72f-12cf8bce2f78)

Review the directory /etc/httpd/modsecurity.d/activated_rules to make sure that the rules were loaded.


![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/e113a708-e3fe-4918-b996-4b9ea443da22)


**Do not forget to restart Apache web server**

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a0204096-42ad-4b75-bc60-02e91895db4f)


## `Submission`

Screenshot of a 'ls' of /etc/httpd/modscurity.d/activated_rules showing that the rules were installed.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/09303730-fd2b-46ce-9bfb-64bc4b4d8862)

Screenshot showing that the  /var/log/httpd/modsec_audit.log was created 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/24aff4c2-4033-4f55-aa0c-d27caf2ec74b)
