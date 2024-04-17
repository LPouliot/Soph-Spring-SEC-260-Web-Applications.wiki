# IIS Install and Configuration -  Class Activity

# `IIS Install and Configuration`

1. Copy and Start-up WinSrv01-Base.ova VM

2. Download: [https://drive.google.com/file/d/1r7xFvOEYl-TS-F1XVT95TGyaCk2wV9r7/view?usp=sharingLinks to an external site.](https://drive.google.com/file/d/1r7xFvOEYl-TS-F1XVT95TGyaCk2wV9r7/view?usp=sharing) 

3. Open VMware Workstation, navigate to Open WinSrv01-Base1.ova, and import it.
* Download the file above and open up VMware in the background
* Open file and double click on the downloaded file

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/b8e09888-2c8d-4fdb-8256-1a59cdd8b768)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/1b634034-6224-4ff3-8217-8af5403dc00f)


4. Launch VM in VMWare Workstation after checking for Bridged Networking w/ 4G RAM.
* Clicking on the VM and look for settings 
* Click OK once completed 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f9bd8412-6945-4f73-b37e-e4413c24a7cd)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/62896ddf-6daa-4aed-90b1-56bc2e6072fd)


5. Login as sec260: 2616

***

# `Install IIS on Windows Server`

### In Server Manager, select Dashboard, and click Configure the local server-Add roles and features.

In the Add Roles and Features Wizard, on the Before You Begin page, click Next.

On the Select Installation Type page, select Role-based or Feature-based Installation and click Next

On the Select Destination Server page, select Select a server from the server pool, select the name of your computer, and click Next.

On the Select Server Roles page, select Web Server (IIS).

Make sure "Include Management Tool" option is checked and click Add Features. click Next.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c1df86f7-efd1-46c4-824e-3210962e4bd7)

On the Select Features page, notice the preselected features, and then click Next.

On the Web Server Role (IIS) page, click Next.

On the Select Role Services page, note the preselected role services, and then click Next.

Click Install - which will build a static-content web server.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f5ff4f7a-2cc9-4f1c-94e1-40f76462566d)

On the Installation Progress page, confirm that your installation of the Web Server (IIS) role and required role services completed successfully, and then click Close.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d23d78b1-3b78-4f8d-93bd-b0c89c3b968e)

To verify that IIS installed successfully, enter the following into a web browser on your Windows 10 Workstation:
* IP addr - 192.168.7.191

http://<IP_Address_of_your_Windows_server 

You should see the default IIS Welcome page.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/0e1b2603-6158-4e85-8839-84905a08c9c5)

***

# `Add a Website to IIS`

Open IIS Manager

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a673d59a-21e6-4e1a-a1bf-0725f3bc6620)

In the Connections pane, right-click the Sites node in the tree under the server name, and then click Add Website.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d291b755-fa18-4463-b1f5-12c0b8b6c168)

In the Add Website dialog box, enter a friendly name for your website in the Site name box.

In the Physical path box or click the browse button (...) to navigate the file system

Browse to c:\inetpub and Make a New Folder called SEC260Site

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/1aa953f7-b116-4ee0-bc35-7efdf0349a23)

Accept the defaults for the Bindings to have the server run on port 80

Check "Start Website Immediately" and click OK

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/e67d0875-5cac-4525-923f-0a5f5a04f7ac)

Accept warning for duplicate binding - this means that our new site will be used instead of the default site.

From IIS Manager - Highlight Default Website and click "Stop"

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/203b2647-54e9-4b83-ac2d-f776532abe0e)


Then, Highlight your new website and click "Start"

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/4f9c143a-93a8-49ed-bad4-0b6cf7a0c636)


***

# `Configure Anonymous Authentication`

### Anonymous authentication gives users access to the public areas of your website without prompting them for a user name or password. You can configure anonymous authentication by using the default anonymous user account (IUSR), or you can set up a local user account for anonymous users.

In Home View for Your Website in IIS Manager, double-click Authentication.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/4d965d5a-42ca-47a2-80cb-dd0f4323eb02)

On the Authentication page, select Anonymous Authentication.

In the Actions pane, click Edit to set the security principal (user credentials) under which anonymous users will connect to the site.

In the Edit Anonymous Authentication Credentials dialog box, select one of the following options:
* We want IIS to run by using the account that is currently specified on the property page for the application pool, select Application pool identity. By default, this identity is the IUSR account.
* Click OK

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/446f3094-62be-4e15-9465-958ab57002dc)


***

#  `Set "Default Document"`

Open Notepad

Add some text to a file like: "SEC 260 Test Page for <your first name>"

Within Notepad, save file as "sec260.html" on your desktop and Make sure to change Save as type to "Any" or it will add an additional .txt . Then move the .html file to c:\inetpub\SEC260Site .
* Drag and drop the HTML notepad file from the host file explorer into the VM desktop 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/bce7a673-0b32-4252-80e1-91714aee07f6)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d38b0e5d-05be-485c-93fc-318c6ce50f5d)

Go to IIS Manager and Highlight your website

Double click Default Document: then Add - Enter sec260.html

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/508c67c9-8f49-458e-b9d3-891ef9083e20)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/09c2037e-fe50-4be9-a082-9e438f73cbb3)

Move sec260.html to the top of the list

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ded05aae-cd25-4993-acef-49c77641f0d3)

Click on your website in the Connections pane - and then Restart under Manage Website

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/303926aa-9769-47cd-b9a1-c9dd9ba62f20)

Reload your page from a browser - you should see your text from the sec260.html file

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/8ec65951-16c4-416f-b9f6-9db51cabaa1d)


***

# `Submit`

### Screenshot of IIS Server Manager with your website created 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/80a40761-12cc-43bb-bd2f-593e5fce837e)

### Screenshot of your page in a browser

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f4017cdb-1c65-482c-8b67-b039aee15db1)

### Screenshot of web server log's contents where you saw first displayed the default IIS Welcome page

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/529c03f1-52e7-463d-9165-f92472acf9b4)


# `Lab Questions`

### What is the default user account that runs IIS?
* For IIS, the local account or default user account is called IUSR_MachineName. This is the default account created by IIS when Anonymous authentication is enabled, which is both used by the File Transfer Protocol (FTP) and the HyperText Transfer Protocol (HTTP).  However, in IIS, the built-in account (IUSR) replaced the IUSR_MachineName and IIS_IUSRS replaced the IIS_WPG group. This account resembles a network or a local service account. 
* [Resource](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/iis/www-authentication-authorization/default-permissions-user-rights)

### Where is the path of the default location for websites with IIS?
* When it comes to making a website using IIS, the default website configuration is installed in the C:\inetpub\wwwroot directory in the web server and serves as the default root to hold websites hosted by IIS. This is completed by creating a site in the ApplicationHost.config file, this entry specifies the network binding for the site and maps to a location in the file system. 
* [Resource](https://learn.microsoft.com/en-us/iis/get-started/getting-started-with-iis/create-a-web-site)

### What is the default path for web server logs?
* When IIS is installed, the default path for web server logs can be found in %SystemDrive%\inetpub\logs\LogFiles. By default, the IIS utilizes the World Wide Web Consortium, or W3C log file format, however, this can be changed to IIS, NCSA, or Custom. Logging can easily be found by looking into the Internet Information Services (IIS) Manager and entering the server name of choice. On the home page should be the logging icon, which can be clicked. This is also the correct area to change the default settings for logging, such as log destination and entry counts. 
* [Resource](https://learn.microsoft.com/en-us/iis/configuration/system.applicationhost/sites/sitedefaults/logfile/)

