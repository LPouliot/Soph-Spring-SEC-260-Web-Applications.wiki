# HTTPD on CentOS

### `A. Check Connection`

1.  Type "ip addr" to see if you have an IP - write down IP for later. "ping -c1 google.com" for good measure.
* IP - `10.0.17.49/24`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8e638db2-8a12-4cb7-85b8-37d1d2177b49)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a6cecb17-0b1f-467b-8ea6-c97d3992660a)


### `B. Set-up Apache/HTTPD`

1. Install Apache/httpd with: yum install -y httpd 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7da491db-5530-4ee6-afaf-6e316b32739b)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4a62389a-18bc-435d-9e25-2c0cedf2bdea)


2. You need to allow http through the firewall: firewall-cmd --permanent --add-port=80/tcp

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/50ec739c-07ee-45ae-ba9d-509053da3fdd)

3. Reload firewall config: firewall-cmd --reload

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/de09240a-6cdb-4666-9054-ba755bb734d0)

4. Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4793a523-30d5-4009-936d-78f1ea5d63d3)

5. Start the httpd service: systemctl start httpd

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/183ee3fa-d424-4e82-934d-1506b7d80b3b)

6. Let's check the current Apache status: systemctl status httpd
* Do Ctrl C to get out

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cee017c1-eb14-434e-a62c-798d64d079ed)


### `C. Testing your server`

1. On the web server, let's curl it: curl http://10.0.17.49 | grep "Test Page"   

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ce97daa3-1ee1-475b-8816-c7144cf4c534)

2. Start your Kali VM
* username: champuser
* password: Lily

3. Open a web browser 

4. Navigate to URL "[http://Your_IP_Here"Links to an external site.](http://your_ip_here"/)
* http://10.0.17.49

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0b10fa3e-f294-4f8b-900d-e87685a73acc)

`Deliverable-1: Submit Screen Capture of curl's command's output`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9e71fca1-a429-4b04-9686-855e28418472)


`Deliverable-2: Submit screen capture of Apache Test Page`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fce3ae60-cfc8-4abb-9440-55cfe890407c)


### `Basic HTML Page`

1. Go to "/var/www/html" as root in Rocky

This is the default root directory of the web server, which you will use frequently!

2. Use vi to create a file called index.html. Also once done, you'll need save the file before anything html can be seen!

Check out "VI-Help-Sheet" under Lecture for help on VI

3. Create a html doc using the follow as guideline

`<html>`
 `<head>`
   `<title>`
     `Title goes here`
   `</title>`
 `</head>`
 `<body>`
   `stuff goes here`
 `</body>`
`</html>`
