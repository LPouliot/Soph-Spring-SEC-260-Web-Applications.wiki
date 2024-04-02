# Reflective and Stored XSS Activity

The website [https://xss-game.appspot.com/Links to an external site.](https://xss-game.appspot.com/) has some interesting XSS challenges.

To start to get familiar with simple XSS methods, do the first 2 levels of the game.

**Level 1 covers Reflective XSS**

**Level 2 covers Stored XSS**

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

