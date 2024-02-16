# Decrypting TLS in Wireshark

## If Wireshark knows the session key of a TLS session (the symmetric that gets created) it can decode encrypted TLS packets.

## Systems can store these keys in a logfile if the SSLKEYLOGFILE environmental variable is set.  Some browsers (Chrome and Firefox) will look for this variable and store the keys there.

### `I. Tell Windows to create the Log File`

**1) On your Windows VM, go to Environment Variables**

**2) Create a new System Variable:**
* Variable name: SSLKEYLOGFILE
* Variable Value: c:\users\champuser\sslkeylog.log

### `II. Test Logging`

**1) Kill all running instances of any browser (if any)**

**2) Open Chrome and go to any HTTPS website**

**3) Look in Windows Explorer for logfile you created above**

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





