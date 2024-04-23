# IIS Security Implementation-Class Lab

## Follow-up Lab to IIS Security Research:

### Using your IIS server VM from last session, implement 4 of the security controls you researched in your IIS homework assignment.
* http://192.168.7.187

***

# Submit:

Brief Description of each control

Screenshot showing that the control was implemented

***

# `Request Filtering`

## Brief Description

Enabling filtering rules is vital for safety, as they can restrict the types of HTTP requests that IIS processes. Blocking specific HTTP requests through filters can help prevent harmful requests from reaching the server. These attacks could be Cross-Site Scripting (XSS), XSRF, and Path Traversals, all types of attacks that have already been discussed in class.

## Steps taken to implement them 

Open up the Internet Information Services (IIS) Manager and look for the specific webpage that is going to be changed. Make sure to be in the default website home page before entering Request Filtering 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/08ff7fd9-b549-44cc-95ce-b43770baa817)

From there, there are options to choose from. These include File Name Extensions, Rules, Hidden Segments, URLs, HTTP Verbs, Headers, and Query Strings. All of these can be changed, such as their settings. Adding and denying inputted material is also allowed. For this test, head into the HTTP Verbs section and find Deny Verb 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/89016431-540a-4bea-b068-ffd3393b84c9)

To avoid others using scripting, it's a good idea to get rid of verbs that are commonly used in scripting, then the IIS can pin point a request that has the denied verbs and stop it from working.

The image below shows the website before the HTTP verbs were added

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/885c3db6-a868-429d-81c2-7448ba2b9c2c)

Now, use the Deny Verb section and include ?, <, and >
* VERY IMPORTANT - make sure to go into Edit Feature Settings and uncheck Allow unlisted verbs

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ff6ae8fe-53cb-4179-b1fe-dc0c844c2423)

Exit the homepage and refresh the website, then head back to the browser page and refresh that too. Now there should be an error. 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/df918617-d1c0-42d9-aa1c-b6dab6c22acb)


***
# `Choose The Best Authentication Method for The Purpose`

## Brief Description

When only the basics are applied for authentication, the password is only encoded and not encrypted, which means it is more vulnerable to packet sniffing and decoders. A way to ensure protection is by using Secure Sockets Layer, or SSL. This allows the entire session, including the password, to be encrypted. 

## Steps taken to implement them 



***
# `Never let code-detailed errors leak`

## Brief Description

When an application errors or if something goes wrong, a message is displayed to the user letting them know what happened, along with a more detailed error message to the localhost, but the detailed message should never be sent to the client.

## Steps taken to implement them 



***
# `Use HTTPS and Certificates`

## Brief Description

HTTPS is a method used for security, as it is a protocol that encrypts data exchanged between web servers and clients. It prevents tampering, spoofing, and any other forms of eavesdropping. To utilize HTTPS, a digital certificate is needed from a trusted certificate authority, or CA, which verifies the web server's identity and authenticity.

## Steps taken to implement them 
