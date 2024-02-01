# GET-Post-Reading Review
# Refer to the Class Slides to answer the following questions:

## [Notes from prior classes to help answer the questions](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/wiki/Notes12)

## [Along with slides from the class](https://docs.google.com/presentation/d/17DlcyPs0VwNudC_2s7EnmUOeMYM_mt7F/edit#slide=id.p1)

## 1. Examine the following HTTP Request:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/85888366-3859-4043-a27f-57e6980fcd07)

A. What is the HTTP Method used for this request (remember - methods are what we ask the server to do)?
* The example above is an HTTP GET request method. Request messages request an action from a web server, and GET sends data within the message of the URL. It can be cached and remains on the browser history while POST cannot.  

B. How can you differentiate between lines from the Header and the Body?
* When looking for headers, which are important metadata about the message, it is important to know the form. The form of a header is "name : value". The body the the content is returned to the client and it mostly contains HTML code and can only be found in responses (POST). 

C. Does this Request have a Body - if so, what is it?
* This request does not have a body. If it did, it would be using the POST method and would include the HTML code found on the website the packets are pulling from. 


## 2. Review the following Form in HTML:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/223d465b-7cd4-4369-9a0a-24237682b4a7)

A. If you filled out the form with your first name and favorite color and hit submit, what is the GET request that is sent to the php file?
* When using GET request, it sends data within the message URL. In the lab for deliverable one, it shows a GET request after filling out the information on the website. For this example, it would be the name and favorite color. The start line of the GET request will include the name and color that the user put on the website. 

B. Would the request after the Submit have anything in the body?
* The request after the submission would be asking for input from the next file that is inserted into the HTML code shown above. The input type is tasked to carry the responses from the user input as they interact with the website. 

## 3. Review the following Start Line of a HTTP Request:

### `GET /test/demo_form.asp?first_name=cindi&last_name=cyber HTTP/1.1`

A. What does the information after the “?” tell you?
* In the Get HTTP request after the ?, it is asking for the input found inside of the variables first_name and last_name, which are cindi and cyber. 


## 4. Look at the following Form:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/420fdc37-03bf-4a5b-8451-d5fabff867db)

A. Describe what occurs when someone fills it out and hits Submit - how does the web server know what the user filled in?
* When a person fills out the submission form on the website, the form action in the HTML code is put to use. The variables fname and pet is what store the input from the user. Another request is sent to gather information from welcom_get.php and the variables are carried with it to be used for the next file. 





