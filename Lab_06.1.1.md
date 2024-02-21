# MiTM Proxy Class Activity

## Objective: Intercept an Encrypted Session to understand how attacks against the human protocol can lead to breaches

### Note: This is not an attack on the SSL/TLS protocols.  It is an attack on the host (e.g. malicious code) or an attack against a user (e.g. social engineering, carelessness, etc.).  Also, organizations may deploy SSL/TLS proxies to filter traffic, as well.

MITMProxy is a tool that is used to demonstrate MITM attacks, particularly with SSL/TLS.  MITMProxy works by intercepting all HTTP and HTTPS requests and makes the request on behalf of the client and returns the results. 

Since it is able to intercept the HTTPS request, it has the ability to decrypt the communication channel and use its own SSL/TLS method to retrieve the website.  The time after the decryption occurs leaves the data open to an attack, such as simply sniffing the data for sensitive information or even modifying the data in transit.  MITMProxy is able to stop an SSL/TLS connection, allow inspection of the data and then modify it before it passes it on to the intended server.

Commercial Proxies work the exact same way.  This allows the anti-virus and other intrusion detection software to drop malicious traffic before it gets back to the client within an organization.

***

## Configure MitmProxy to intercept all web traffic.  Configure Chrome Web Browser to use the attacking host as a proxy

### Run the proxy with no options in Kali VM:
*  mitmproxy

### You will see a screen which has no contents, but a [0] at the bottom left and "?:help [*:8080] at the bottom right on a blue bar.
* `NOTE:` You can change the port if you want by checking the switches shown in the 'help' output from the command you ran earlier (./mitmproxy -h).

* `KALI` - Notes: may need to update mitmproxy with: easy_install --upgrade pip  and then  pip install mitmproxy

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9a2e9719-8762-449e-b1c3-d21e170bb7ff)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d59e461d-d1ff-40ba-96be-6003af30f6b1)


### Configure Windows 10 to use Kali as the proxy
* Let's first start Chrome with security options disabled:

Create a **.bat file** with the following content and start chrome using this .bat file

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fd0ef7a4-f539-4384-9758-2939e827a0f5)

Go to settings

Type proxy

Choose open your computer's proxy settings

Check "Use Proxy Server"

### Enter IP address of your Kali VM and port 8080 (my example:)
* `NOTE:` This process is being done manually for the purposes of demonstration of this lab.  However, malicious software can modify the configuration files for Firefox etc. and inject their own Proxies IP address.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6c94a350-f95e-4118-a3b6-d3a9c9c267af)


### In Chrome- through the file created, browse to a site like http://burlingtoncityarts.org . Watch the MITMProxy screen in Kali.  Notice how you can see all traffic.  That is how a standard proxy works.

### `Submit Screenshot of MitmProxy capturing the traffic Burlington City Arts GET Request`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/bf9dff79-fe5a-4a21-97c5-e5d6b97d40f0)

***

## Intercept and View HTTPS Traffic

### In Chrome - Browse to [https://login.comcast.net/login](https://login.comcast.net/login) - you should receive some certificate errors - and after last weeks lab you should know why!

### `Submit: Why is a certificate error displayed? (sentence or two)`
* The error found when trying to access the Comcast login page was the 301 error. An HTTP 301 error is when the page the user is looking for has been moved to a new location, usually when the URL structure has changed or the website hosts a different domain name. 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a0a6c262-0852-47e4-a7a8-bf1e854ed3bb)


###  Malware can also add CA's to the certificate store - so:

Browse to http://mitm.it

Click on the Windows icon (read the instructions first)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fa887270-3cb8-4fb4-8b45-26847b9d3fa0)

Note: if the site doesn't link, then View Source to view the raw HTML & it's relative reference. 

Click on the .p12 file to install the MiTM Proxy CA cert

Important: Make sure to change the Certificate Store during the certificate import. Select Trusted Root Certification Authorities.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6875bb07-ae39-4b04-bba9-e4a92ec3892b)

### Browse to https://wikipedia.org - You should not receive any certificate warnings

### `Submit: Why are was Wikipedia now able to load with no cert warnings?`
* Installing mitmproxy's certificate authority, although malware, creates a new certificate using SSL or Secure Sockets Layer. Although these certificates that are created by attackers can include malware that gives the attacker more access to personal information, especially when it comes to Man-in-the-middle attacks as they could read potential information such as passwords or usernames.
* [Resource](https://www.trendmicro.com/en_za/research/21/i/analyzing-ssl-tls-certificates-used-by-malware.html)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/deb78e6b-0628-46c1-a5ab-2cea433f614e)


### View the Kali mitmproxy window. You can now see GET's and other traffic that would be encrypted in a traffic capture.
* (You can now continue with secure Chrome - instead of the one you have started with .bat file)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4790341b-5334-4b9b-acee-cd019e9b5518)


###  Search for Champlain College in Wikipedia


### Review the MitmProxy output and find a request that shows the search for Champlain College.  

### `Submit a screenshot of MITM Proxy Logs showing in clear text what would be encrypted in a normal traffic capture.`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/654b7252-e39d-43f6-b041-195fb2f90e72)


###  Go Deeper: Can you capture a username and password?  Go to any encrypted login page on the Windows VM.  You should be able to find the POST packet in the MITM Proxy Window on Kali.  Go into the details and you should see the user/pass. Post screenshot of the clear text password.
* Used Animal Jam Login Page

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f91861d6-7f97-4323-8d9e-a77879a349b1)


***


## Configure MITMProxy to modify the Victim’s network traffic in real-time.

By default MITMProxy is a "confidentiality" attack because the attacker is able to view information that is not intended for them to see. 

An “availability” attack would be performed if the attacker shuts down the proxy - in this case stops MITMProxy.  This prevents your partner from accessing the Internet because the proxy is no longer available.

A particularly dangerous type of attack is the modification (integrity) of data.  MITMProxy supports modifying data on the fly.  That means modifying data in transit.  MITMProxy can stop a connection, allow you to view it, and then arbitrarily modify data.  This is what SSL is supposed to protect you against, right?

### On Kali - type "q" and answer yes to quit mitmproxy

### Then restart mitmproxy with the command:

### sudo mitmproxy --map-remote "|https://champlain.edu|https://uvm.edu"

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c29d6579-be62-4f32-b4b0-4a01c147fcc1)

### Type [https://champlain.eduLinks to an external site.](https://champlain.edu/) in your web browser

### `Submit: a screen capture of the mitmproxy flow showing the Champlain query and UVM results.`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c99165e8-db7e-40a4-819c-f1b3d7d254a3)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c71019dd-fb20-4157-9bc2-783363d4bb7c)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/78ffe4be-eea1-41f9-9e36-12cc369ec0f7)


### Perform your own "replacement" with terms and sites of your choosing
(also check out the options of --modify-body and --modify-headers: https://docs.mitmproxy.org/stable/overview-features/#modify-body)

### `Submit: Screenshot of your custom replacement`
* Replacement:  sudo mitmproxy --map-remote "|https://www.ford.com/|https://www.lingscars.com/"

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8cf3ae2e-2d7f-49b4-9ee4-20af1f95f0ff)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8017914d-195d-4a43-9aa1-0edaf024528b)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5cbe8116-dc54-47bc-aff8-f0e6fa9a2064)


### `Submit: Identify one reason a malicious actor might use the MITM replacement?`
* One reason why a malicious attacker would use MITM replacement is to lure the victim into a false website. The attacker could create a website that looks as identical as possible to the original, like a Facebook login, then use MITM replacement to direct the victim to their website. The victim will then put in their login information on the fake website and press the button to log in. The attacker can have the button direct the victim to the real website, which will ask them to log in again. This could look like the login attempt didn't work and refreshed if the victim didn't realize the website was fake.   






