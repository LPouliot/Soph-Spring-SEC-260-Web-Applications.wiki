# Telnet, NC, CURL and HTTP

### Start your rocky (CentOS) web server and make sure you have a DHCP address.

To see parts of the tree (using -n with a number to see a specific amount) 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/0d2e1033-ffb9-421b-bdd6-1bc73eafde8f)

Checking to see if I have DCHP 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f0caf702-6c25-4499-9d54-83fa64df29df)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d7444c27-ee94-49d1-80f5-4db4e609f689)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/1b25a9a9-40b0-4558-9844-58918122b7dd)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/cc8553f3-38fe-49e9-a7fb-388a7be4fa8e)

### `DCHP Is just the Rocky IP Address - 10.0.17.49`



### 1. Use telnet (likely needing to install) to connect to your web server and retrieve a web page.  You will have to manually type the HTTP Message Request Start Line. Take a screen shot showing the text html you received from the server.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/101e8484-622b-4a3f-bf61-99d98a42c52b)

### `Connecting to 10.0.17.49 via telnet`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/548a5295-22f5-431b-afd3-6408e50c1285)

**Take a screenshot of the results**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/d43fbb9f-51ed-470a-b86e-994f9bfe6c19)



### 2. Use the nc command to query the web server and return only the headers of a web page.
* The Netcat ( nc ) command is a command-line utility for reading and writing data between two computer networks. The communication happens using either TCP or UDP. The command differs depending on the system ( netcat , nc , ncat , and others) 

`yum update` **first on the computer**

`Yum install nc` **To install netcat**

**Take a screenshot of the results**
* [How do I interactively type \r\n-terminated query in netcat? - Super User](https://superuser.com/questions/942217/how-do-i-interactively-type-r-n-terminated-query-in-netcat)

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/70bb2b70-650d-4259-a265-cbd28453be0a)


### 3. Now try using the curl command to connect to the web server and retrieve a web page.
* I had some help from Savannah Ciak as she had experience using this command in one of her other classes 
* Her notes can be found here [Savannah's GitHub](https://github.com/savannahc502/SavC-TechJournal-SEC300/wiki/Lab-2---ElasticSearch-Queries).

**Take a screenshot of the results.**

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c2942c88-2e8f-4f8a-9c87-e96b22d403e3)

