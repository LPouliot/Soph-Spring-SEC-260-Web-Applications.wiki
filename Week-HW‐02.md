# HTTP Capture Homework Assignment

1. Run Wireshark in Windows VM

2. Download and install Wireshark: [https://wireshark.org/download.htmlLinks to an external site.](https://wireshark.org/download.html)

3. Start a Wireshark capture on the active interface (look for the interface that is recording packet activity) Make sure you do not click the link until you start the capture or the DNS Query (Step 5) won't happen because the IP will be cached.

4. Open a new browser window and connect to http://apache.org/

5. After the page loads, stop the capture.

6. Find the DNS Query packet and the DNS Response packet for your computer's lookup of the website's IP address. 

7. Insert screenshot(s) of the packets into a document. If the DNS Query does not appear, then try flushing your DNS cache:

ipconfig /flushdns <on Windows via CLI>
8. Find the 3 packets of the TCP handshake between your workstation and the server.  Insert screenshot(s) of the packets into a document.

9. Find the packet from the server that contains the HTML page. Insert a screenshot of that packet.

10. Submit individual targeted screenshots, calling out the particular packets needed. (You need to highlight the correct packets for points)