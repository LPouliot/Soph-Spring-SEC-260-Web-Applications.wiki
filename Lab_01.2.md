# HTTPD on CentOS

`A. Check Connection`

1.  Type "ip addr" to see if you have an IP - write down IP for later. "ping -c1 google.com" for good measure.


`B. Set-up Apache/HTTPD`

1. Install Apache/httpd with: yum install -y httpd 

2. You need to allow http through the firewall: firewall-cmd --permanent --add-port=80/tcp

3. Reload firewall config: firewall-cmd --reload

4. Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")

5. Start the httpd service: systemctl start httpd

6. Let's check the current Apache status: systemctl status httpd