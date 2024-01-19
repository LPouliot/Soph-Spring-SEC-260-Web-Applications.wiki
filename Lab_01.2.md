# HTTPD on CentOS

## `A. Check Connection`

1.  Type "ip addr" to see if you have an IP - write down IP for later. "ping -c1 google.com" for good measure.
* IP - `10.0.17.49/24`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8e638db2-8a12-4cb7-85b8-37d1d2177b49)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a6cecb17-0b1f-467b-8ea6-c97d3992660a)


## `B. Set-up Apache/HTTPD`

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


## `C. Testing your server`

1. On the web server, let's curl it: curl http://10.0.17.49 | grep "Test Page"   

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ce97daa3-1ee1-475b-8816-c7144cf4c534)

2. Start your Kali VM
* username: champuser
* password: Lily

3. Open a web browser 

4. Navigate to URL "[http://Your_IP_Here"Links to an external site.](http://your_ip_here"/)
* http://10.0.17.49

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0b10fa3e-f294-4f8b-900d-e87685a73acc)


### `Deliverable-1: Submit Screen Capture of curl's command's output`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9e71fca1-a429-4b04-9686-855e28418472)


### `Deliverable-2: Submit screen capture of Apache Test Page`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fce3ae60-cfc8-4abb-9440-55cfe890407c)


## `Basic HTML Page`

1. Go to "/var/www/html" as root in Rocky
* cd - change directory
* pwd - to check where you are in the directory 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cab2d687-2a98-4508-991c-f13b092db59f)

**This is the default root directory of the web server, which you will use frequently!**

2. Use vi to create a file called index.html. Also once done, you'll need to save the file before anything html can be seen!
* use i for insert
* use the esc button to exit
* :w - to write `DO THIS OR IT WILL NOT SAVE`
* :wq - to write and quit

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/22cc6499-dce3-4f04-a54a-c76fc1d2bd1c)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/abebf2a0-e771-4f8b-beaa-bd229a366a61)

Check out "VI-Help-Sheet" under Lecture for help on VI

3. Create a html doc using the follow as guideline

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/46e3e186-66b8-4a78-b06e-d484e51f140e)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b6ef802b-508e-45a8-aaad-83cfe5b25abd)

Tips: vi reminder (vi the_filename) will open the file in insert mode:

* ESC will take you out of Insert Mode
* Pressing the "i" key will put you back in Insert Mode
* When all changes are done: ESC (to exit Insert Mode) then ":" will put you in Command Mode then "wq" to write-quit (save) the file.
* cat index.html to see the file

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ffc8a3b1-6da4-40cd-b1f1-5c7231467436)

Can you see the page from your workstation's browser?

### `Deliverable-3: Screenshot of a browser rendering your web page`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0596292a-1b0d-4f64-9f5d-089c2caba27c)


## `Adding PHP`

1. Install PHP with: yum install php php-common php-cli php-curl

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/bd4b0c36-f6ad-4c9c-9f1b-effec9502740)

2. Test PHP: php -v

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/113bac69-1c84-4db3-a5a3-4a6259ed1650)

3. Restart httpd: systemctl restart httpd

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/adba2f09-adf2-490b-94b6-5ef967f21c13)

4. Testing httpd: systemctl status httpd
* Do Ctrl C to exit

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/55a94409-1582-4219-b13a-507d274037bd)

5. Edit index.html with the following content:
* vi index.html
* :w TO SAVE
* :wq to quit

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e8c201ec-c9c8-4ba4-b974-58316633984c)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/72235dee-6ce2-4acf-8e8d-3bc9a4e5294a)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9a9c36d6-154c-411b-87a8-a89fcaf2cbe5)

6. Changing the extension:  mv index.html index.php

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b3859131-9f30-4cd0-b0cf-b810db918d54)


### `Deliverable-4: Screenshot of a browser rendering your web page with PHP added`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d19c81de-748e-4c7a-945d-c8365058ee37)

## `Personalizing Your Page`

Check out: [https://www.w3schools.com/html/Links to an external site.](https://www.w3schools.com/html/) 

add some custom content to your page including a few different tags
* (e.g. For text styles: h1 p For lists: ul li)
* Images I used for help

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/538cd597-d2da-4c52-84e8-6476b7548784)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/19e4a627-bcbc-4836-9982-31c180fbe18f)


### `Deliverable-5: Screenshot of a browser rendering your personalized web page`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/74888631-9a50-4c89-9649-b61c98dd9ae7)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/bae94295-e8ad-46c2-8d07-66bd0a6dbb39)
