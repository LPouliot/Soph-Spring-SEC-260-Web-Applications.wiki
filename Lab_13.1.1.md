# OWASP Class Lab 2- Gruyere

As we continue exploring the OWASP vulnerabilities, for this class lab we will work with Google Codelabs Gruyere site - the "cheesiest site on the web!"

Working on your own or in groups of 2, connect to the Gruyere site at [https://google-gruyere.appspot.com/#0__hackers](https://google-gruyere.appspot.com/#0__hackers)

(Can work together, however both must upload via Canvas.)

Click Continue, & review 'Using Gruyere' section with quick tasks to familiarize yourself with the features of Gruyere. Then in a new tab, go to [https://google-gruyere.appspot.com/start](https://google-gruyere.appspot.com/start) to start your instance of the Gruyere site.

If stuck on characters, there are plenty of ASCII tables & HTML URL Encoding References online.

***

## Notes

To access Gruyere, go to https://google-gruyere.appspot.com/start. AppEngine will start a new instance of Gruyere for you, assign it a unique id and redirect you to https://google-gruyere.appspot.com/123/ (where 123 is your unique id).

Each instance of Gruyere is "sandboxed" from the other instances so your instance won't be affected by anyone else using Gruyere. You'll need to use your unique id instead of 123 in all the examples.

The Gruyere source code is available online so that you can use it for white-box hacking. You can browse the source code at https://google-gruyere.appspot.com/code/ or download all the files from https://google-gruyere.appspot.com/gruyere-code.zip. 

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
  * `https://google-gruyere.appspot.com/452433792141375179080755835968487115970/%3Cscript%3Ealert(1)%3C/script%3E`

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
  * 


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

Stored XSS va HTML Atrribute





* Brief description of how each of the XSS exploits works

***

## Challenge 2 - XSRF

Find a way to trick someone into deleting one of their Snippets

## **Submit:**
* Screenshot demonstrating the CSRF exploit

* Brief description of how CSRF and XSS can be used together


***

## Challenge 3 - Information Disclosure by Path Traversal

See if you can read the contents of the  "secret.txt" file on the Gruyere server using a path traversal attack. Hint: you will likely need to use percent encoding to specify the path in the browser

## **Submit:**
* Screenshot of the secret.txt file contents

* What was the URL you used to access the file?


***

## Challenge 4 - Data Tampering by Path Traversal

Follow the challenge hints and see if you are able to overwrite the existing secret.txt file with a new one that you created.

Hint: After you replace the secret.txt file - try and load it from a different browser session as there seems to be some session issues that will keep the old file loading even if you clear the cache.

## **Submit:**
* Screenshot of the new secret.txt file contents being served by the Gruyere app

* Briefly describe how an attacker could use this file replacement vulnerability to compromise a web server
