# Client and Server Side Input Validation

### 1) Utilize the form1.php from previous contents by adding the JavaScript verification on fname field:


### 2) Try to enter first name as a less than 6 character string from Kali web browser:


### `Deliverable-1: Screenshot of the alert displayed at web browser when form is submitted with a First Name that is less than 6 characters.`



### 3) Right click on your web browser and click "Inspect"


### 4) Find the script from the html page part of the code:


#### `Deliverable-2: Screenshot of the script displayed at web browser while being inspected. Like the one above.`


### 5) Start burp application and burp web browser


### 6) Navigate to your form


### 7) Once you see the form, before submitting, make sure that the Intercept is on:


### 8) Fill the First Name with a value that is more than 5 characters and Submit


### 9) Find the fname value section captured in Burp and change it to a string that is less than 5 characters:


### 10) Click Forward and observe the web page in burp browser. Should be similar to this:


### `Deliverable-3: Screenshot of burp browser displaying your name in less than 5 characters. Like the one above`

## Lets add server side validation

### 11) Edit the form1action.php with the following content:


### 12) Repeat steps 7 to 9 


### `Deliverable-4: Screenshot of burp browser displaying the new message. Should be similar to this:`






