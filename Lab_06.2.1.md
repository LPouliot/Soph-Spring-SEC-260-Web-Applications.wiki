# Client and Server Side Input Validation

### 1) Utilize the form1.php from previous contents by adding the JavaScript verification on fname field:

**Used [Lab_03.1.1](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/wiki/Lab_03.1.1) to find the directory needed to find form1.php**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a9e34e2a-b7c0-471d-97d6-6ddb64c8b5ce)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/97c71d7e-ce36-4c6a-b37c-56495a2b0d15)


### 2) Try to enter first name as a less than 6 character string from Kali web browser:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/bbfd765d-fd1a-421c-9483-7975959bf126)

## Troubleshooting:
### The Javascript wasn't working

**First I tried just a simple test to make sure it was working**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/effe79d9-a59c-46e1-a47b-6265d5473ca4)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3d52a003-eaef-4074-ad69-cfb09feb92d4)

**Then I tried to apply the needed code. I used ld instead of Id**

`THE var nameField = document.getElementBy**I**d("fname").value`


### `Deliverable-1: Screenshot of the alert displayed at web browser when form is submitted with a First Name that is less than 6 characters.`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1fa3f6bf-d9b6-4cf5-91af-3a016ff394e7)


### 3) Right click on your web browser and click "Inspect"

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/dd16142e-6796-44b6-af0c-6f3279ed78ea)

### 4) Find the script from the html page part of the code:

### `Deliverable-2: Screenshot of the script displayed at web browser while being inspected. Like the one above.`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b176345f-d2a6-4048-88a6-d26466d4f1ff)

### 5) Start burp application and burp web browser

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0bf0b368-f755-49d6-9c0d-af5d6722e58d)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5a6022b4-10dc-472b-8a46-af1d944e6244)

### 6) Navigate to your form

### 7) Once you see the form, before submitting, make sure that the Intercept is on:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3dbe7692-54bd-495d-98b7-043e7f71febc)


### 8) Fill the First Name with a value that `is more than 5 characters` and Submit


### 9) Find the fname value section captured in Burp and change it to a string that is less than 5 characters:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/28514a58-647c-456e-9940-51380c27605d)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3def77a7-7512-4ef2-acb1-88fe4a5428fc)


### 10) Click Forward and observe the web page in burp browser. Should be similar to this:

**Once forwarded, just go back to the form page and it should have forwarded anyway**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4681ad9d-6509-4319-a683-cd8db756657c)

### `Deliverable-3: Screenshot of burp browser displaying your name in `less than 5 characters`. Like the one above`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cd4134c1-f9ba-4d3b-a433-8e335337f072)


## Lets add server side validation

### 11) Edit the form1action.php with the following content:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/6ab09974-5114-408b-bfac-9b6cd3e3d57b)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f0ff0969-31f5-47a3-94f0-a0a88c8f6a5b)


### 12) Repeat steps 7 to 9 and forward it


### `Deliverable-4: Screenshot of burp browser displaying the new message. Should be similar to this:`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/13c5d4a1-8e70-4f62-a786-17c40ecca0ed)






