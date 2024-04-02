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

* https://xss-game.appspot.com/level1/frame?query=<script>alert(1)</script> 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5bc811e2-7ff3-41e7-8bb7-56571f767c65)


### **Level 2 covers Stored XSS**

Follow the hints and see if you can trigger the "pop-up"

### `Submit:`

1. Screenshots of successful completion of Levels 1 and 2

2. Brief explanation of Reflective XSS and how it works in your own words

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

Look at how the <img src> tag is built - where does num come from?  Can you figure out how to use the <img src=no_file onerror='alert("VulnerableToXSS")'> test?

Hint- pay attention to the single quotes in the img src tag.

