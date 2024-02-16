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

**5) Do not go on to the next step until you see key data**

**6) Close the .log file**


###  `III. Configure Wireshark`

**1) Open up Wireshark > Edit > Preferences**

**2) Click on Protocols and browse to TLS**

**3) Under Pre Master Secret Log File - browse to the file you created above**

### `Restart Wireshark`

**4) Start a capture**

**5) Browse to https://192.168.4.243 until you see its page display**

**6) Stop capture**

**7) View results and filter on IP address above**

**8) Can you find GETs and Responses decrypted? Can you see the content?**

**9) Post a screenshot of the keys in your SSL KeyLog file and post a screenshot of decrypted SSL packet in Wireshark with the super secret phrase!**





