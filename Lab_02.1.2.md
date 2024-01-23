# HTTPD-Change Port

### As we have seen, by default Apache (HTTPD) server listens on Port 80. However, a lot of web applications may change the default port so it is important to be familiar with:
* Changing the port in the Apache Configuration
* How clients handle non-default ports in the URI

### Using your simple CentOS web server, configure the following:

### Using the Rocky VM

1. Set up Apache to listen on port 8008. Use your online searching skills to find the exact config change needed. 
* [How to Change Port of Apache Webserver](https://dwops.com/blog/how-to-change-port-of-apache-webserver/)




2. Once you make the change, restart Apache (systemctl restart httpd). Are you able to load the page from a browser on your host machine? Why does it fail?

3. Update firewall to allow port 8008 (firewall-cmd is the command - figure out how to add TCP 8008). Don't forget to reload the firewall config after changes.

4. Submit Screenshot of your site running on port 8008.