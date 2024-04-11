# OWASP Class Lab 2- Gruyere

Continue exploring the OWASP vulnerabilities and work with Google Codelabs Gruyere site * The "cheesiest site on the web!"

Connect to the Gruyere site at [https://google-gruyere.appspot.com/#0__hackers](https://google-gruyere.appspot.com/#0__hackers)

Click Continue, & review 'Using Gruyere' section with quick tasks to familiarize yourself with the features of Gruyere. Then in a new tab, go to [https://google-gruyere.appspot.com/start](https://google-gruyere.appspot.com/start) to start your instance of the Gruyere site.

If stuck on characters, there are plenty of ASCII tables & HTML URL Encoding References online.

[Online resource if needed](https://www.forensicxs.com/google-gruyere/)

***

## Notes

AppEngine will start a new instance of Gruyere for you, assign it a unique id and redirect you to https://google-gruyere.appspot.com/123/ (where 123 is your unique id).

Each instance of Gruyere is "sandboxed" from the other instances so your instance won't be affected by anyone else using Gruyere. You'll need to use your unique id instead of 123 in all the examples.

The Gruyere source code is available online so that you can use it for white-box hacking. You can browse the source code at https://google-gruyere.appspot.com/code/ 

### Two important factors:

**Black box hacking**
* Finding security bugs by experimenting with the application and manipulating input fields and URL parameters, trying to cause application errors, and looking at the HTTP requests and responses to guess server behavior. * You do not have access to the source code, although understanding how to view source and being able to view http headers (as you can in Chrome or LiveHTTPHeaders for Firefox) is valuable

**White-box hacking**
* You have access to the source code and can use automated or manual analysis to identify bugs

## About the Code

Gruyere is small and compact. Here is a quick rundown of the application code:
* [gruyere.py](https://google-gruyere.appspot.com/code/?gruyere.py) is the main Gruyere web server
* [data.py](https://google-gruyere.appspot.com/code/?data.py) stores the default data in the database. There is an administrator account and two default users.
* [gtl.py](https://google-gruyere.appspot.com/code/?gtl.py) is the Gruyere template language
* [sanitize.py](https://google-gruyere.appspot.com/code/?sanitize.py) is the Gruyere module used for sanitizing HTML to protect the application from security holes.
* [resources/...](https://google-gruyere.appspot.com/code/) holds all template files, images, CSS, etc.

## Features and Technologies

Gruyere includes a number of special features and technologies which add attack surface. We'll highlight them here so you'll be aware of them as you try to attack it. Each of these introduces new vulnerabilities.

* HTML in Snippets: Users can include a limited subset of HTML in their snippets.
* File upload: Users can upload files to the server, e.g., to include pictures in their snippets.
* Web administration: System administrators can manage the system using a web interface.
* New accounts: Users can create their own accounts.
* Template language: Gruyere Template Language(GTL) is a new language that makes writing web pages easy as the templates connect directly to the database. Documentation for GTL can be found in [gruyere/gtl.py](https://google-gruyere.appspot.com/code/?gtl.py).
* AJAX: Gruyere uses AJAX to implement refresh on the home and snippets page. You should ignore the AJAX parts of Gruyere except for the challenges that specifically tell you to focus on AJAX.


## Using Gruyere

To familiarize yourself with the features of Gruyere, complete the following tasks:

* View another user's snippets by following the "All snippets" link on the main page. Also check out what they have their Homepage set to.
* Sign up for an account for yourself to use when hacking. Do not use the same password for your Gruyere account as you use for any real service.
* Fill in your account's profile, including a private snippet and an icon that will be displayed by your name.
* Create a snippet (via "New Snippet") containing your favorite joke.
* Upload a file (via "Upload") to your account.

***

## Challenge 1 - XSS

On the right side of the Codelab page, you will find links to challenges.  To further understand XSS techniques, complete the following 3 challenges:

* Reflected XSS
  * What we want is a URL that when clicked on will execute a script
  * `https://google-gruyere.appspot.com/394886650258592655532006110088360463980/%3Cscript%3Ealert(1)%3C/script%3E`

* Stored XSS
  * What we want to do is put a script in a place where Gruyere will serve it back to another user. What we want to do is put a script in a place where Gruyere will serve it back to another user.
  * Created a user (with a user and pass that I will never use) to get the profile settings
  * Create a new snipit using the command `<img src=“NoFile.gif” onerror=alert(‘Alert(2)’)>` and submit it, which will prompt the error
  * Some other scripts would be: `<a onmouseover="alert(1)" href="#">read this!</a>` and `<p <script>alert(1)</script>hello` and `</td <script>alert(1)</script>hello`
  * There are multiple failures in sanitizing the HTML. Snippet 1 worked because onmouseover was inadvertently omitted from the list of disallowed attributes in [sanitize.py](https://google-gruyere.appspot.com/code/?sanitize.py). Snippets 2 and 3 work because browsers tend to be forgiving with HTML syntax and the handling of both start and end tags is buggy.

* Stored XSS via HTML Attribute
  * You can also do XSS by injecting a value into an HTML attribute. Inject a script by setting the color value in a profile.
  * Head over to the profile to mess with Profile Color
  * The color is rendered as style='color:color' when looking at inspect elements, can insert and HTML attribute that executes a script 
  * `yellow' onload='alert(2)' onmouseover='alert(Alert3)`
  * You may need to move the mouse over the snippet to trigger the attack. This attack works because the first quote ends the style attribute and the second quote starts the onload attribute.
  * You'll note that this attack uses both onload and onmouseover. That's because even though W3C specifies that onload events is only supported on body and frameset elements, some browsers support them on other elements. So if the victim is using one of those browsers, the attack always succeeds. Otherwise, it succeeds when the user moves the mouse. It's not uncommon for attackers to use multiple attack vectors at the same time.

The hints and documentation on the Codelab site will help you with your testing.

## Notes

In a **reflected XSS attack**, the attack is in the request itself (frequently the URL) and the vulnerability occurs when the server inserts the attack in the response verbatim or incorrectly escaped or sanitized. The victim triggers the attack by browsing to a malicious URL created by the attacker.

In a stored XSS attack, the attacker stores the attack in the application (e.g., in a snippet) and the victim triggers the attack by browsing to a page on the server that renders the attack, by not properly escaping or sanitizing the stored data.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a4cacbc5-3753-4e89-ba56-290babc378fc)


## **Submit:**
* Screenshot showing successful exploitation for each of the 3 XSS exploits

Reflected XSS

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/64c24c1e-7e0f-4930-bcaf-c5a1e686bc21)

Stored XSS

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/0c9c7e6f-007b-472b-863a-813f23abb7d9)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/39986e0d-e4e5-4c86-8f82-ef45e31c6f99)

Stored XSS via HTML Attribute

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/95423e26-047a-467d-a641-1a008b7ba865)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/77d3c419-aec0-46cc-990b-8617182c9b32)

* Brief description of how each of the XSS exploits works

Reflected XSS
* Reflected Cross-Site Scripting is a type of inject attack where scrips are inserted into websites and reflected off the web server, usually as an error or any response that has some or all input sent to the server as part of the request. Usually, they are delivered to the victim through email or on a website and can be activated when the user clicks on the link. The injected code then travels to the affected website and then back to the user's browser, where the code is executed. 

Stored XSS
* Stored Cross-Site Scripting is another form of XSS but instead the injected script is stored on servers like databases, forums, and comment fields,  instead of the user interface. A victim retrieves the malicious code from the server when it requests information from the web browser's stored information. 

Stored XSS via HTML Attribute
* Stored Cross-Site Scripting via HTML Attribute is another form of XSS but malicious code is injected into the server through HTML or JavaScript. This is completed by this script being inserted into user-input sections where the application accepts them and stores them in a database. What separates this attack from a regular stored XSS is the uses of HTML attributes such as, `src`, `href`, `onmouseover`, and `onclick`. They can be activated when certain events occur, such as an image uploading, a mouse being moved over a certain link, or when something is clicked. 

[Resource for Reflective and Stored XSS](https://owasp.org/www-community/attacks/xss/)

[Resource for Stored XSS via HTML Attribute](https://portswigger.net/support/exploiting-xss-injecting-into-tag-attributes)

***

## Challenge 2 - XSRF

Find a way to trick someone into deleting one of their Snippets

* XSFR
  * The goal here is to find a way to perform an account changing action on behalf of a logged in Gruyere user without their knowledge. Assume you can get them to visit a web page under your control.
  * What is the URL used to delete a snippet? Look at the URL associated with the "X" next to a snippet.
  * `https://google-gruyere.appspot.com/394886650258592655532006110088360463980/deletesnippet?index=0`
  * You could set your Gruyere icon to this URL and the victim would be exploited when they visited the main page.
  * index=1 or index=2 or any number works 

## Notes

The previous section said "If the user submits a form that says they wish to purchase an item, it's OK to trust that data." That's true as long as it really was the user that submitted the form. If your site is vulnerable to XSS, then the attacker can fake any request as if it came from the user. 

But even if you've protected against XSS, there's another attack that you need to protect against: cross-site request forgery.

When a browser makes requests to a site, it always sends along any cookies it has for that site, regardless of where the request comes from. Additionally, web servers generally cannot distinguish between a request initiated by a deliberate user action (e.g., user clicking on "Submit" button) versus a request made by the browser without user action (e.g., request for an embedded image in a page). 

Therefore, if a site receives a request to perform some action (like deleting a mail, changing contact address), it cannot know whether this action was knowingly initiated by the user — even if the request contains authentication cookies. An attacker can use this fact to fool the server into performing actions the user did not intend to perform.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/13bc59e9-73c1-42f1-aafe-132f6675f314)


## **Submit:**
* Screenshot demonstrating the CSRF exploit

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f91513ab-db53-4e70-a401-4a2a70c20f89)

https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/4c040600-77fb-4b97-afab-06e3d5026879

* Brief description of how CSRF and XSS can be used together
  * Cross-Site Request Forgery and Cross-Site Scripting can be used together to create vulnerabilities. For a mini explanation, CSRF is an attack that forces a user to complete unwanted actions on a web application for which they are currently authenticated. It attacks a victim to send an HTTP request to a target without their acknowledgment to complete a malicious action as the victim. Both CSRF and XSS affect web-based applications. When these two work together, an external attacker can allow infiltration and an escalation of privilege to gain private resources. A good example of this is phishing, where email or phone messaging is utilized to have the victim click on a malicious link that contains CSRF and XSS to gain content, send information, and download any malicious content without the victim knowing. 

[Resource](https://www.infosecinstitute.com/resources/application-security/csrf-xss-lethal-combination/#:~:text=One%20common%20form%20of%20this,without%20the%20unsuspecting%20user's%20knowledge.)

***

## Challenge 3 - Information Disclosure by Path Traversal

See if you can read the contents of the  "secret.txt" file on the Gruyere server using a path traversal attack. Hint: you will likely need to use percent encoding to specify the path in the browser

* Information Disclosure by Path Traversal
  * This isn't a black box attack because you need to know that the secret.txt file exists, where it's stored, and where Gruyere stores its resource files. You don't need to look at any source code.
  * How does the server know which URLs represent resource files? You can use curl or a web proxy to craft request URLs that some browsers may not allow.
  * `https://google-gruyere.appspot.com/394886650258592655532006110088360463980/../..%2fsecret.txt`


## Notes

Most web applications serve static resources like images and CSS files. Frequently, applications simply serve all the files in a folder.

the user can use a path traversal attack to read files from other folders that they shouldn't have access to. For example, in both Windows and Linux, .. represents the parent directory, so if you can inject ../ in a path you can "escape" to the parent directory.

If an attacker knows the structure of your file system, then they can craft a URL that will traverse out of the installation directory to /etc. For example, if Picasa was vulnerable to path traversal (it isn't) and the Picasa servers use a Unix-like system, then the following would retrieve the password file:

`https://www.picasa.com/../../../../../../../etc/passwd`


## **Submit:**
* Screenshot of the secret.txt file contents

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ff89a25c-3279-47e5-8b95-fb736b57525d)

* What was the URL you used to access the file?
  * The URL used to access the file was `https://google-gruyere.appspot.com/394886650258592655532006110088360463980/../..%2fsecret.txt`

***

## Challenge 4 - Data Tampering by Path Traversal

Follow the challenge hints and see if you are able to overwrite the existing secret.txt file with a new one that you created.

Hint: After you replace the secret.txt file - try and load it from a different browser session as there seems to be some session issues that will keep the old file loading even if you clear the cache.

* Data tampering via path traversal
  * This isn't a black box attack because you need to know about the directory structure that Gruyere uses, specifically where uploaded files are stored.
  * If I log in as user brie and upload a file, where does the server store it? Can you trick the server into uploading a file to ../../secret.txt?
  * Created  a user brie/../... and uploaded a secret.txt file with the preferred text 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/4ba3d357-0820-434c-bb18-05d5daeba65b)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/92685493-2d56-4ac3-aa1b-2dc690fde460)


## **Submit:**
* Screenshot of the new secret.txt file contents being served by the Gruyere app

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/49c2f54d-6605-4f4f-99d4-382641fd8823)

* Briefly describe how an attacker could use this file replacement vulnerability to compromise a web server
  * These types of attacks happen when web browsers allow users to upload files without validating names, file size, file type, and the content it has inside. There are a few reasons why file uploading or replacement can cause problems. Some of those include server-side and client-side attacks or DOS attacks. Server-side attacks deal with malicious web-shell scripts that allow the attacker to run commands and look through files while client-side attacks deal with cross-site scripting (XSS). DoS attacks use the upload function of the web browser to overwhelm the server through overuse. 
* [Resource](https://www.we45.com/post/how-to-exploit-file-upload-vulnerabilities-and-how-to-fix-them)
