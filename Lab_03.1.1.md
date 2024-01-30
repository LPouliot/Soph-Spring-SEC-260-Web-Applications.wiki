# GET & POST Capture

***

`# REMINDER: FROM NOW ON THE PORT WILL BE BACK TO 80 AND NOT 8008 `

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/90bd245e-d164-4dd3-8525-91d5f6093a97)

***

## 1. Start Rocky

## 2. Navigate to /var/www/html

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/25e668df-3190-4a14-a732-b7a21161f794)

## 3. Create a page called form1.php

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ec96e8a4-77d5-4b21-9773-d1911d23751e)

## 4. Add the following content:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2af8e269-c41d-4ebf-9023-61ea4bfba4d8)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7d335f24-b15b-4c0f-bde1-95f0def78ac4)

## 5. Test your form from Kali web browser. Do not submit yet. We did not create the page that would capture the form submit.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1e98deed-6b44-4740-9fac-f3a4f5649c7e)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5a11d07a-7ade-4665-a400-5b32fff09635)

## 6. Now create another page called form1action.php with the following content:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/84c42c7d-373e-4545-a5aa-20de7d624207)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3632cf3a-f836-43e0-b03e-1c65088bbf27)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/41ebb656-a2c2-48e5-baf2-cc43a9687e07)

## 7. Start burpsuite in Kali

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fb4fd5c9-ceb9-4a1f-860d-7492ed5eba16)

## 8. Temporary project -> next, Start burp

## 9. Go to Proxy tab and click on "Open browser" (You might have to enter the default password of the VM)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ca8fd52c-7bed-42a2-b0ac-6a5e5b4a34fa)

## 10. Navigate to your form1.php in Burp Browser

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2ad1813b-67fd-497d-a4ab-54e68402abf9)

## 11. Fill and submit the form

## 12. Go back to burp application and find the packet that have your name and last name submitted as GET request.

## `Deliverable-1: Screenshot of browser's GET request with the parameters shown in burp application`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/84aa0eda-9281-4ccc-85df-b539c97f9fbb)

## `Deliverable-2:  Screenshot of server's response`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/666b0a1f-590d-465e-a18a-54c7abce23da)

## 13. Now alter your code and change the delivery method to POST in your form. Also receive the data with POST in form1action.php

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e3276386-738e-4d9a-9734-d6af9585d400)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f48f9c10-4f54-4b4c-8c57-1736b034d2c0)

## 14. Utilize burp application and browser to repeat the the steps 10-12 for POST method. 

## `Deliverable-3: Screenshot of browser's POST request with the parameters shown in burp application`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7376eca0-add4-45c8-bc68-066634680602)
