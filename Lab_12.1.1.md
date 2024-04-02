# Reflective and Stored XSS Activity

The website [https://xss-game.appspot.com/](https://xss-game.appspot.com/) has some interesting XSS challenges.

To start to get familiar with simple XSS methods, do the first 2 levels of the game.

### **Level 1 covers Reflective XSS**

Mission Description
* This level demonstrates a common cause of cross-site scripting where user input is directly included in the page without proper escaping.

* Interact with the vulnerable application window below and find a way to make it execute JavaScript of your choosing. You can take actions inside the vulnerable window or directly edit its URL bar.

Mission Objective
* Inject a script to pop up a JavaScript alert() in the frame below.

* Once you show the alert you will be able to advance to the next level.

Results

* `https://xss-game.appspot.com/level1/frame?query=<script>alert(1)</script>` 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5bc811e2-7ff3-41e7-8bb7-56571f767c65)


### **Level 2 covers Stored XSS**

Mission Description
* Web applications often keep user data in server-side and, increasingly, client-side databases and later display it to users. No matter where such user-controlled data comes from, it should be handled carefully.

* This level shows how easily XSS bugs can be introduced in complex apps.

Mission Objective
* Inject a script to pop up an alert() in the context of the application.

* Note: the application saves your posts so if you sneak in code to execute the alert, this level will be solved every time you reload it.

Results 

* `<img src=“NoFile.gif” onerror=alert(‘Alert(2)’)>`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/7a96ef58-91f9-4667-8297-f149ab354ca2)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/05dadb86-d9b8-42f3-a392-e2dd71225035)



### `Submit:`

1. Screenshots of successful completion of Levels 1 and 2
* Already completed at above

2. Brief explanation of Reflective XSS and how it works in your own words
* Reflective XSS is a type of cross-site scripting attack that utilizes a script that is injected into trusted websites. This sets up a trap for any unexpected users who click on the link that is set up to attack the website they are visiting. This type of attack can be found in user-created sections like forums or comment sections. XXS will allow harmful data to be inserted into a routine transaction, like a web request in the shape of a form. These type of attacks can also lure a user into a HTTP request when clicking on the malicious link through email or a webpage that seems safe. 

* [Resource](https://www.veracode.com/security/reflected-xss#:~:text=Reflected%20XSS%20is%20a%20kind,the%20website%20they%20are%20visiting.)

3. Brief explanation of Stored XSS and how it works in your own words
* Instead of attacking the web server, this type of SXX attack goes for the user's browser by injecting and storing malicious code into web applications and servers. The application finds this request safe processes the user's input and stores it into the database. From there, each time content is displayed to other users, the malicious code is executed in their browsers. This then allows the attackers to preform actions in a user's session and steal data or other sensitive information. This is the most dangerous type of cross-site scripting as users don't have to click on a link or do anything for this malicious code to be run. 

* [Resource](https://brightsec.com/blog/stored-xss/#:~:text=XSS%20is%20an%20attack%20technique,code%20on%20the%20application%20server.)

***

### `Optional Challenge: XSS-Game Level 3`

Review this snippet of source code for the Level 3 Site:

```
<script>
      function chooseTab(num) {
        // Dynamically load the appropriate image.
        var html = "Image " + parseInt(num) + "<br>";
        html += "<img src='/static/level3/cloud" + num + ".jpg' />";
        $('#tabContent').html(html);
 
        window.location.hash = num;

```

Look at how the <img src> tag is built - where does num come from?  Can you figure out how to use the `<img src=no_file onerror='alert("VulnerableToXSS")'>` test?

Hint- pay attention to the single quotes in the img src tag.

Mission Description
* As you've seen in the previous level, some common JS functions are execution sinks which means that they will cause the browser to execute any scripts that appear in their input. Sometimes this fact is hidden by higher-level APIs which use one of these functions under the hood.

* The application on this level is using one such hidden sink.

Mission Objective
* As before, inject a script to pop up a JavaScript alert() in the app.

* Since you can't enter your payload anywhere in the application, you will have to manually edit the address in the URL bar below.

Results 
* THERE WAS AN ATTEMPT 
* This is how far I got: `https://xss-game.appspot.com/level3/frame#<src='/static/level3/cloud3' onerror='alert()'.jpg'/>`