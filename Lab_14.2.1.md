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
* [Enable Security in IIS Manager](https://www.transpara.com/knowledge-base/enable-security-iis-manager/#:~:text=set%20secure%20access%3A-,In%20IIS%20Manager%2C%20click%20the%20virtual%20directory%20for%20which%20you,Enable%20Windows%20Authentication)
* [Visual KPI Security and Encryption Overview](https://www.transpara.com/knowledge-base/visual-kpi-security/)

Three different levels 
* The interfaces-the parent directory of the interfaces (data sources)
* WebService (Designer)
* Visual KPI Server instance (website)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/cffc3a68-8a28-4c0a-8b3e-093c7b47e038)

Access can either be opened or closed for the server when it is closed, the user has to authenticate with a username and a password 

For opening access, enter ISS Manager and open Authentication through open features
 
![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a4e385f8-793b-4523-8bdf-df5b6b00d406)

Enable anonymous authentication and enable Windows authentication 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a52f1ea4-6b87-4c76-83cc-c8a51eb519d0)

To set secure access, disable anonymous authentication and enable windows authentication

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d59a1cff-1166-4739-85f2-b162530a827c)

***
# `Never let code-detailed errors leak`

## Brief Description

When an application errors or if something goes wrong, a message is displayed to the user letting them know what happened, along with a more detailed error message to the localhost, but the detailed message should never be sent to the client.

## Steps taken to implement them 

Opening the machine.config file located in %systemroot%\Microsoft.NET\Framework\<framework version>\Config found in the <system.web> section and adding the tag should be the first step in removing the detailed error. Next, going into the features view in IIS Manager of the selected server, open .NET error pages and edit the modal setting to On or Remote in settings. Heading back to the Features view and editing Error Pages to Custom error pages or Detailed errors for local requests and custom errors for remote requests. These options will now allow errors to be custom-made and manually created to prevent users from seeing any personal data from detailed errors. 

***
# `Use HTTPS and Certificates`

## Brief Description

HTTPS is a method used for security, as it is a protocol that encrypts data exchanged between web servers and clients. It prevents tampering, spoofing, and any other forms of eavesdropping. To utilize HTTPS, a digital certificate is needed from a trusted certificate authority, or CA, which verifies the web server's identity and authenticity.

## Steps taken to implement them 
* [Enabling SSL on your web server](https://enterprise.arcgis.com/en/web-adaptor/10.3/install/iis/enable-https-on-your-web-server-server-.htm)

In ISS Manager, head to the connections page and select Server Certificates 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/3d52d955-b504-4f2a-9b19-5df4d3fccb23)

Go over to actions and create a domain certificate 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ef98d554-0da8-424d-ba1a-3b30c73c6bea)

In Distinguished Name Properties, enter the required information on the certificate:
* Common Name: give a fully qualified domain name of the machine
* Other Sectors: enter information for specific organization and location
* Click Next when done

Go to Online Certification Authority, click select, and choose the certification authority the domain will sign. If nothing is there, check in the Specify Online Certification Authority. 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/6d7d7fe2-be65-40a1-bee6-8120cf2f9fa0)

To bind the certificate to the website with the website hosting the Web Adaptor, it must be bound to port 443 in IIS. 

Select the site in tree view on the actions page and choose bindings 
* If port 443 is not there, click add and type, then select https.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/e6d75d40-5bfb-4de1-b390-18a7903fc1bf)

From SSL certificate down-down, select the certificate name and then OK

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b2e708bb-e723-4581-b417-5d018fa87f68)

To check the web adaptor's configuration:
* `https://webadaptor.domain.com/arcgis/webadaptor`

To check the HTTPS request to the ArcGIS Server Manager:
* `https://webadaptor.domain.com/arcgis/manager`



