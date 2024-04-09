# OWASP Class Lab 2- Gruyere

As we continue exploring the OWASP vulnerabilities, for this class lab we will work with Google Codelabs Gruyere site - the "cheesiest site on the web!"

Working on your own or in groups of 2, connect to the Gruyere site at [https://google-gruyere.appspot.com/#0__hackers](https://google-gruyere.appspot.com/#0__hackers)

(Can work together, however both must upload via Canvas.)

Click Continue, & review 'Using Gruyere' section with quick tasks to familiarize yourself with the features of Gruyere. Then in a new tab, go to [https://google-gruyere.appspot.com/start](https://google-gruyere.appspot.com/start) to start your instance of the Gruyere site.

If stuck on characters, there are plenty of ASCII tables & HTML URL Encoding References online.

***

## Start Gruyere

Your Gruyere instance ID is 452433792141375179080755835968487115970.

WARNING: Gruyere is not secure.

Do not upload any personal or private data.

Never Used User: Guinea

Never Used Pass: 123Piggy

***

## Challenge 1 - XSS

On the right side of the Codelab page, you will find links to challenges.  To further understand XSS techniques, complete the following 3 challenges:

* Reflected XSS

* Stored XSS

* Stored XSS via HTML Attribute

The hints and documentation on the Codelab site will help you with your testing.

## Notes

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/bba11f2d-f0af-4b95-b0a4-7871601e0db9)




### **Submit:**
* Screenshot showing successful exploitation for each of the 3 XSS exploits

* Brief description of how each of the XSS exploits works

***

## Challenge 2 - XSRF

Find a way to trick someone into deleting one of their Snippets

### **Submit:**
* Screenshot demonstrating the CSRF exploit

* Brief description of how CSRF and XSS can be used together


***

## Challenge 3 - Information Disclosure by Path Traversal

See if you can read the contents of the  "secret.txt" file on the Gruyere server using a path traversal attack. Hint: you will likely need to use percent encoding to specify the path in the browser

### **Submit:**
* Screenshot of the secret.txt file contents

* What was the URL you used to access the file?


***

## Challenge 4 - Data Tampering by Path Traversal

Follow the challenge hints and see if you are able to overwrite the existing secret.txt file with a new one that you created.

Hint: After you replace the secret.txt file - try and load it from a different browser session as there seems to be some session issues that will keep the old file loading even if you clear the cache.

### **Submit:**
* Screenshot of the new secret.txt file contents being served by the Gruyere app

* Briefly describe how an attacker could use this file replacement vulnerability to compromise a web server
