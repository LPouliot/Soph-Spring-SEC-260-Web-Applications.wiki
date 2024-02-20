# Heartbleed and Extended Validation Assignment

# I. Heartbleed

## The past two weeks we have been studying HTTPS and TLS/SSL.  Perhaps the most well-known and widespread vulnerability affecting TLS on the Internet was Heartbleed.

## Disclosed in April 2014, Heartbleed affected more than 500,000 (about 17%) of the world's secure web servers (those with certificates signed by Trusted Certificate Authorities). 
* In your own words (and with proper citation when necessary), describe the function and purpose of the Heartbeat Extension for OpenSSL.
* Again in your own words, describe the behavior of the Heartbeat Extension and the vulnerability that was discovered.
* Describe how the vulnerability could be exploited and the impact of that exploitation. Pay particular attention to the topics we have covered in class.

The function and purpose of Heartbeat for OopenSSL was to keep a secure connection running even if no data was being exchanged between the server and the client. SSL is a request model, as a client requests a payload and length while the receiving end just needs to send back the same payload. This exploit impacts versions 1.0.1 through 1.0.1f in OpenSSL and appeared on March 2012. The vulnerability Heartbleed bug found and implemented in OpenSSL was the readable memory of the device’s system through the internet, which an attacker could exploit. Then the attacker could compromise these private keys through this vulnerability along with any personal information. There are important factors when it comes to the vulnerability found. The specific versions of OpenSSL held a flaw with the TLS/DTLS functionality, which allowed an attacker to grab private memory, mainly from the OpenSSL library in 64k chunks. This library held primary and secondary keys along with sensitive data. 


***

# II. Extended Validation Certificate

## In recent years, many secure websites have implemented Extended Validation Certificates (EV Certs).
* In a few sentences, define an EV Cert and how is it different that a standard (aka Domain Validation) certificate
* What are the criteria for issuing/acquiring an EV Certificate
* As a user how do you know that a site is using a different EV Cert? (different browsers may have their own methods of indication)


An Extended Validation Certificate, or EV Cert, is a type of TLS and SSL certificate. It verifies that the certificate holder has completed vetting and background checks while making sure that websites are legitimate and authentic. They are required for banks and large companies and it requires a lot of checks to verify the website maintains an accurate existence and identity. For the Domain Validation level, it is fairly short and requires the user only to apply control of the domain or URL that is used for the website. It is not as extended as Extended Validation. The main criteria for acquiring an EV Certificate is through a 16-point check. Some examples include website domain, website owner, the user’s legal and physical operational existence, and identity. All of this and more is needed to create an authenticated EV certificate. The best method when it comes to finding out if a site is using an EV certificate or not is by looking for the green in the address bar in the browser. Any yellow or red URLs are a warning, and the certificate may be expired or seen as a risk. Having no color at all or no padlock in the URL  means that the site is not encrypted and it’s best not to include any personal information that could become a risk if seen by a malicious attacker. Anything with a padlock, HTTPS, or the color blue is seen as an encrypted and secure website to use, as it has a Secure Socket Layer or SSL certificate.  Although these sites do not provide site ownership anyone can include SSL certificates on these sites. 
