# IIS Security Assignment

## Using your IIS Server from the previous Lab:

1. Locate 4 URLs on the Internet that discuss how to secure the IIS  web server.

2. Post the 4 URLs as part of your submission.

3. Select 4 security controls that you will implement into your IIS web server (next Class Lab)

## SUBMISSION:  

**List of sites you found to secure IIS.**

[Security Best Practices for IIS 8 - by Mircosoft Build](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/jj635855(v=ws.11))

[9 Steps to Securing IIS - by Roberta Bragg in Redmod](https://redmondmag.com/articles/2001/08/01/9-steps-to-securing-iis.aspx)

[Main steps to secure Apps and APIs in your IIS webserver - by Walter Filho in Medium](https://medium.com/@wasantosfi/main-steps-to-secure-apps-and-apis-in-your-iis-web server-9ff667154cf3)

[What are the most effective ways to secure IIS? - by Steve Bakanov in Linkedin](https://www.linkedin.com/advice/3/what-most-effective-ways-secure-iis-skills-it-services-y6inc)

**4 Security controls + their descriptions.**

From Microsoft Build
* Request Filtering
  * Enabling filtering rules is vital for safety, as they can restrict the types of HTTP requests that IIS processes. Blocking specific HTTP requests through filters can help prevent harmful requests from reaching the server. These attacks could be Cross-Site Scripting (XSS), XSRF, and Path Traversals, all types of attacks that have already been discussed in class. The request filter scans any incoming requests and rejects anything that matches the rules, displaying what is unwanted, depending on what is set up in the filtration settings. All websites and FTP sites must have protection that includes filter rules. By default, IIS rejects requests for users to gain critical code segments along with items in the file name extensions. Other items other than URLs include HTTP (such as GET and POST). Other requirements can be added to the filter, such as request lengths in URLs, query strings, and header size. These size filters do help with any attacks like DoS or Denial-of-service. Not only can these filters be configured on specific websites, but they can also be configured server-level to apply to all websites hosted on that same server. 


From Redmond
* Choose The Best Authentication Method for The Purpose
  * Even though anonymous access will do well for websites, wanting to configure authentication to allow account users to access personal data will require more secure options. When only the basics are applied for authentication, the password is only encoded and not encrypted, which means it is more vulnerable to packet sniffing and decoders. A way to ensure protection is by using Secure Sockets Layer, or SSL. This allows the entire session, including the password, to be encrypted. Utilize integrated Windows authentication to allow negotiations of Kerberos and NTLM, but this has to be set manually as it isn't passed through a firewall by default. However, this requires clients to have trusted certifications when using the website. When it also comes to the default website root, denying access to the IUSR_computername and IWAM_computername accounts is very important. There is a folder level that allows anonymous users access, but it is easy to clear the "Allow inheritable permissions from parent to propagate to this object" checkbox option. 

From Medium 
* Never let code-detailed errors leak
  * When an application errors or if something goes wrong, a message is displayed to the user letting them know what happened, along with a more detailed error message to the localhost, but the detailed message should never be sent to the client. In order to avoid this, there are a few steps that can be taken. Opening the `machine.config` file `located in %systemroot%\Microsoft.NET\Framework\<framework version>\Config` found in the <system.web> section and adding the tag <deployment retail=’true’ /> should be the first step in removing the detailed error. Next, going into the features view in IIS Manager of the selected server, open `.NET error pages` and edit the modal setting to On or Remote in settings. Heading back to the Features view and editing Error Pages to `Custom error pages` or `Detailed errors for local requests and custom errors for remote requests`. These options will now allow errors to be custom-made and manually created to prevent users from seeing any personal data from detailed errors. 
 
From LinkedIn
* Use HTTPS and Certificates
  * HTTPS is a method used for security, as it is a protocol that encrypts data exchanged between web servers and clients. It prevents tampering, spoofing, and any forms of eavesdropping. To utilize HTTPS, a digital certificate is needed from a trusted certificate authority, or CA, which verifies the web server's identity and authenticity is trustworthy. To request and install certificates, head into the IIS manager console or the certreq command-line tool. HTTP Strict Transport Security, or HSTS header can also be used to enforce HTTPS on the web server and prevent attacks. Some other tips are properly configuring website bindings to connect the certificate with the correct domain name and HTTPS port, along with configuring IIS to only use HTTPS by redirecting all HTTP requests into HTTPS, which can be completed manually through settings or the web.config file. Utilizing TLS 1.2 or higher as a strong encryption platform to configure SSL/TLS certificates and disabling older versions is another method of securing IIS. 


