# HTTP Headers Lab


## Google Chrome has a feature to look at headers of website requests

### 1. Click F12 in Chrome to bring up the Developers Window

### 2. Click on Network Tab

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ca3bc80c-5a8b-4cb1-b0fc-73e88bf952dc)

### 3. Browse to [`http`://web.ics.purdue.edu/~gchopra/class/public/pages/webdesign/05_simple.htmlLinks to an external site.](http://web.ics.purdue.edu/~gchopra/class/public/pages/webdesign/05_simple.html)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f8f9c873-f7c5-4843-9d32-1ca7022687fd)

### 4. Under Name on the left - click on 05_simple.html

### 5. Click on the Headers tab on the right - you should see the Request and Response Headers
* What is your the User-Agent from your browser?

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5540bbbb-a1db-48c0-bae3-2aa089432556)

* What is the content-type of the page?

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/19fcac81-2975-42c0-b0d3-61a9377a0086)

* When was the page last modified (might not be set if page has a no-cache directive)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/167b7aba-b449-4a0f-9659-622dab9d03f6)


### 6. Under Name - Click on prettypicture.jpg
* What is the content-type?

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c11a646e-cf31-4fd3-ae34-27ea113b4b6a)

* What is the Referer?

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/00d36b58-87bf-4e72-a695-62f11c5576cd)

* Why do you think the Referer is what is listed (hint: look at the source code of the 05_simple.html page)
* * As the referer tells the server what page the item is coming from, the picture comes from the code found in the 05_simple.html file.  

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f50dbd23-a49e-4d20-986f-b98ea6481c6c)


### 7. Open web page and then refresh in same tab
* Looking at the request and response headers ... Did you get a 304?

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a9eabf86-0da5-443f-8d6f-a5049c901ce4)

* List the specific Request header that is relevant to get a 304 Response.
* * An HTTP 304 not modified status code means that the requested website hasn't been updated since the last time accessed. Typically, the browser will save (or cache) web pages so it doesn't have to repeatedly download the same information.
* * If-None-Match and If-Modified-Since headers are specific to a 304 Response. 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6cbe0d91-b5ad-46f3-b414-e3948f3d352b)




