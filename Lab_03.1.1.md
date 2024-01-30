# GET & POST Capture

## 1. Start Rocky

## 2. Navigate to /var/www/html

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/25e668df-3190-4a14-a732-b7a21161f794)

## 3. Create a page called form1.php

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ec96e8a4-77d5-4b21-9773-d1911d23751e)

## 4. Add the following content:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2af8e269-c41d-4ebf-9023-61ea4bfba4d8)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b1fbe7b6-21c6-46f4-8a1d-e0356141f4aa)


## 5. Test your form from Kali web browser. Do not submit yet. We did not create the page that would capture the form submit.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1e98deed-6b44-4740-9fac-f3a4f5649c7e)


## 6. Now create another page called form1action.php with the following content:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/84c42c7d-373e-4545-a5aa-20de7d624207)


## 7. Start burpsuite in Kali

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fb4fd5c9-ceb9-4a1f-860d-7492ed5eba16)


## 8. Temporary project -> next, Start burp

## 9. Go to Proxy tab and click on "Open browser" (You might have to enter the default password of the VM)

## 10. Navigate to your form1.php in Burp Browser

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2ad1813b-67fd-497d-a4ab-54e68402abf9)


## 11. Fill and submit the form

## 12. Go back to burp application and find the packet that have your name and last name submitted as GET request.

## `Deliverable-1: Screenshot of browser's GET request with the parameters shown in burp application`

## `Deliverable-2:  Screenshot of server's response`

## 13. Now alter your code and change the delivery method to POST in your form. Also receive the data with POST in form1action.php

## 14. Utilize burp application and browser to repeat the the steps 10-12 for POST method. 

## `Deliverable-3: Screenshot of browser's POST request with the parameters shown in burp application`