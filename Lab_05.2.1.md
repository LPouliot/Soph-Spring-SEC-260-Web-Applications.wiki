# Decrypting TLS in Wireshark

## If Wireshark knows the session key of a TLS session (the symmetric that gets created) it can decode encrypted TLS packets.

## Systems can store these keys in a logfile if the SSLKEYLOGFILE environmental variable is set.  Some browsers (Chrome and Firefox) will look for this variable and store the keys there.

### `I. Tell Windows to create the Log File`

**1) On your Windows VM, go to Environment Variables**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0b2f0b43-c38e-4ebd-96ff-0a9f4b0c2075)


**2) Create a new System Variable:**
* Variable name: SSLKEYLOGFILE
* Variable Value: c:\users\champuser\sslkeylog.log

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/5af174a4-fa7b-40cf-8a50-53ab77c51107)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/52f2b260-4a1b-4c82-bc4a-30bf04826171)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/9a2a5c5d-7448-4196-8c43-b399412b7f23)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/392a1bf9-e5e5-4150-93a1-a8a4ffd19b79)

### `II. Test Logging`

**1) Kill all running instances of any browser (if any)**

**2) Open Chrome and go to any HTTPS website**

**3) Look in Windows Explorer (files) for logfile you created above**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/75060f94-fa0f-4f9f-aedb-c7aa759ff108)

**4) Open in Notepad - you should see some key info recorded**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ce44f072-551d-41cc-8d95-45ef8e3499ae)

**5) Do not go on to the next step until you see key data**

**6) Close the .log file**


###  `III. Configure Wireshark`

**1) Open up Wireshark > Edit > Preferences**

**2) Click on Protocols and browse to TLS**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7297b3d8-adfc-4feb-b21e-7a0770293b5f)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/a9f2e2d2-dad4-43d0-b0d9-e98db7663903)

**3) Under Pre Master Secret Log File - browse to the file you created above**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3501c9c6-de6c-40a3-b4ab-c87014fc752f)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d1164529-ea12-4a35-9f6a-76522a26fb69)

### `Restart Wireshark`

**4) Start a capture**

**5) Browse to https://192.168.4.243 until you see its page display**

**6) Stop capture**

**7) View results and filter on IP address above**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d82a3f8b-9687-422f-864e-85f00a2c90b1)

**8) Can you find GETs and Responses decrypted? Can you see the content?**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/86bcc083-cba1-454c-a793-e87cf723c2f1)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b0c7e332-c996-4e6b-9b65-c595ac33ace3)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f7237c79-c56c-4d90-9bd3-7521d01a7a93)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3f74ccf2-25da-4cf5-9ff7-fbf2abc9d37f)


**9) Post a screenshot of the keys in your SSL KeyLog file and post a screenshot of the decrypted SSL packet in Wireshark with the super secret phrase!**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/488bb987-b058-4dd5-979c-dd4b86cf4562)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c8b4d68e-1517-4351-ad2a-756d1f2f2f39)


