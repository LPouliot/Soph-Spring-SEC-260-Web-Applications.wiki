# OWASP Top 10 - Partner Activity

The OWASP Top 10 is an important resource for Web Application Security. We will spend some time over the next few weeks researching the different vulnerabilities, how to protect against them and scan for their presence.

From groups of 2 or 3.

As an introduction, you and your partner(s) will research one of the vulnerabilities and provide the following which you will share with the class:

1) Description of the vulnerability and how it can be exploited.

2) Why malicious actors are interested in the vulnerability and how they can use it to achieve their goals

3) A specific example of malicious activity caused by the vulnerability

4) Specific technical measure that should be implemented to prevent vulnerability

***

FYI: Similar to [Lightning TalksLinks to an external site.](https://en.wikipedia.org/wiki/Lightning_talk) at Tech Conferences, Teams have 15 minutes to complete and be ready to present in class!

***

### `Group 4 - Insecure Direct Object Reference`

Partners: Hanne & Savannah 

***

### Submission:

* Slides containing your findings on questions 1-4, including a Title page with team member names, and a references slide
* As you complete this presentation, think of this as a prep for a conference talk you're about to deliver
* Everyone submits slides in Canvas

***

### Notes:

**IDOR - Insecure Direct Object References** 

**Summary:**

* Insecure Direct Object References (IDOR) occur when an application provides direct access to objects based on user-supplied input. As a result of this vulnerability attackers can bypass authorization and access resources in the system directly, for example database records or files. 

* Allows attackers to bypass authorization and access resources directly by modifying the value of a parameter used to directly point to an object. The application takes user supposed input and uses it to retrieve an object without preforming authorization checks.

**Test Objectives:**

* Identify points where object references may occur.
* Assess the access control measures and if they’re vulnerable to IDOR.


**Examples:**

* A user accessing something can have the application generate something like this:  `https://example.com/user/111`. The 111 is a direct reference to the user's record in the database, (often represented by a private key). If someone changes the number from 111 to 112, then they can gain access to another user's information. This application is vulnerable to Insecure Direct Object Reference as the application didn't properly check if the user had permission to view this 112 user data. 

* Sometimes it doesn't have to be in the URL, but it can show up in the POST body as well.

```
<form action="/update_profile" method="post">
  <!-- Other fields for updating name, email, etc. -->
  <input type="hidden" name="user_id" value="12345">
  <button type="submit">Update Profile</button>
</form>
```

**Prevention**

* Implement access control checks for each object that users try to access through Web frameworks, which are software framework that is designed to support the development of web applications. 

* Use complex identifiers as a defense-in-depth measure along with avoiding exposing identifiers in URLs and POST bodies. Instead, verify the authenticated user from the session information and verify the user's permission every time an access attempt is made 

### References:

[Testing for Insecure Direct Object References](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References#:~:text=Insecure%20Direct%20Object%20References%20(IDOR,example%20database%20records%20or%20files))

[Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html#introduction)


