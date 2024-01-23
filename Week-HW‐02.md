# HTTP Capture Homework Assignment

1. Run Wireshark in Windows VM (win10)

2. Download and install Wireshark: [https://wireshark.org/download.htmlLinks to an external site.](https://wireshark.org/download.html)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/55d76320-69c6-4d5e-803d-73e2c53e05a1)

3. Start a Wireshark capture on the active interface (look for the interface that is recording packet activity) Make sure you do not click the link until you start the capture or the DNS Query (Step 5) won't happen because the IP will be cached.

4. Open a new browser window and connect to `http://apache.org/`

5. After the page loads, stop the capture.

6. Find the `DNS Query packet and the DNS Response packet for your computer's lookup of the website's IP address`. 

7. Insert screenshot(s) of the packets into a document. If the DNS Query does not appear, then try flushing your DNS cache:
* ipconfig /flushdns <on Windows via CLI>

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/baeee6fc-acf8-4ac1-95c8-fa4ec740abf5)

8. Find the 3 packets of the TCP handshake between your workstation and the server.  Insert screenshot(s) of the packets into a document.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d81d6b49-08da-4457-97ca-e879cd11b50c)

9. Find the packet from the server that contains the HTML page. Insert a screenshot of that packet.
* It was not working at first, so I used the command: ipconfig /flushdns
* I also had to clear all browsing data on google chrome in order for it to work

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/dbdab8a0-f79b-4c0c-9ec1-17141f883372)

10. `Submit individual targeted screenshots, calling out the particular packets needed. (You need to highlight the correct packets for points)`