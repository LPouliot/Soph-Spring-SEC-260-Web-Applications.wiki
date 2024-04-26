# IIS Security Implementation-Class Lab

## Follow-up Lab to IIS Security Research:

### Using your IIS server VM from last session, implement 4 of the security controls you researched in your IIS homework assignment.
* http://192.168.7.
 
*** 

# Submit:

Brief Description of each control

Screenshot showing that the control was implemented

***

# $DISCLAIMER$

I tried to get this to work on my VMware but every time I would test my results it would leave me blacklisted. Therefore, I have searched the internet to look for results that would work if I tested them myself. 

***

# `Request Filtering`

## Brief Description

Enabling filtering rules is vital for safety, as they can restrict the types of HTTP requests that IIS processes. Blocking specific HTTP requests through filters can help prevent harmful requests from reaching the server. These attacks could be Cross-Site Scripting (XSS), XSRF, and Path Traversals, all types of attacks that have already been discussed in class.

## Steps taken to implement them 

Open up the Internet Information Services (IIS) Manager and look for the specific webpage that is going to be changed. Make sure to be in the default website home page before entering Request Filtering 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/08ff7fd9-b549-44cc-95ce-b43770baa817)

From there, there are options to choose from. These include File Name Extensions, Rules, Hidden Segments, URLs, HTTP Verbs, Headers, and Query Strings. All of these can be changed, such as their settings. Adding and denying inputted material is also allowed. For this test, head into the HTTP Verbs section and find Deny Verb 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/89016431-540a-4bea-b068-ffd3393b84c9)

To avoid others using scripting, it's a good idea to get rid of verbs that are commonly used in scripting, then the IIS can pinpoint a request that has the denied verbs and stop it from working. Luckily this also works with nouns, such as GET and POST. 

For this example, GET will be used to demonstrate the usage of HTTP Verbs.

Below is what GET looks like when it has not been blocked. It shows everything found on the website

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c8b1c720-a49b-4f29-a774-100851a0ec0e)

Head over to Deny Verb and add GET
* Make sure to go back to the homepage and refresh

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7b669388-2d25-41ea-a19a-4ef8eb7ecd86)

Once the website is refreshed, try the GET request again. This time there should be a different answer

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/539519f6-37a3-42d9-aab4-89173bc03cb2)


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
