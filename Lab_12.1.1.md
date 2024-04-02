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
* 

3. Brief explanation of Stored XSS and how it works in your own words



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