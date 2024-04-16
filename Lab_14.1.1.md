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
On the Select Features page, notice the preselected features, and then click Next.

On the Web Server Role (IIS) page, click Next.

On the Select Role Services page, note the preselected role services, and then click Next.

Click Install - which will build a static-content web server.
On the Installation Progress page, confirm that your installation of the Web Server (IIS) role and required role services completed successfully, and then click Close.

To verify that IIS installed successfully, enter the following into a web browser on your Windows 10 Workstation:

http://<IP_Address_of_your_Windows_server >

You should see the default IIS Welcome page.

***

# `Add a Website to IIS`

Open IIS Manager

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/a673d59a-21e6-4e1a-a1bf-0725f3bc6620)

In the Connections pane, right-click the Sites node in the tree under the server name, and then click Add Website.
In the Add Website dialog box, enter a friendly name for your website in the Site name box.

In the Physical path box or click the browse button (...) to navigate the file system

Browse to c:\inetpub and Make a New Folder called SEC260Site

Accept the defaults for the Bindings to have the server run on port 80

Check "Start Website Immediately" and click OK

Accept warning for duplicate binding - this means that our new site will be used instead of the default site.

From IIS Manager - Highlight Default Website and click "Stop"

Then, Highlight your new website and click "Start"

***

# `Configure Anonymous Authentication`

### Anonymous authentication gives users access to the public areas of your website without prompting them for a user name or password. You can configure anonymous authentication by using the default anonymous user account (IUSR), or you can set up a local user account for anonymous users.

In Home View for Your Website in IIS Manager, double-click Authentication.

On the Authentication page, select Anonymous Authentication.

In the Actions pane, click Edit to set the security principal (user credentials) under which anonymous users will connect to the site.

In the Edit Anonymous Authentication Credentials dialog box, select one of the following options:
* We want IIS to run by using the account that is currently specified on the property page for the application pool, select Application pool identity. By default, this identity is the IUSR account.
* Click OK

***

#  `Set "Default Document"`

Open Notepad

Add some text to a file like: "SEC 260 Test Page for <your first name>"

Within Notepad, save file as "sec260.html" on your desktop and Make sure to change Save as type to "Any" or it will add an additional .txt . Then move the .html file to c:\inetpub\SEC260Site .

Go to IIS Manager and Highlight your website

Double click Default Document: then Add - Enter sec260.html

Move sec260.html to the top of the list

Click on your website in the Connections pane - and then Restart under Manage Website

Reload your page from a browser - you should see your text from the sec260.html file


***

# `Submit`

### Screenshot of IIS Server Manager with your website created 

### Screenshot of your page in a browser

### Screenshot of web server log's contents where you saw first displayed the default IIS Welcome page


# `Lab Questions`

### What is the default user account that runs IIS?

### Where is the path of the default location for websites with IIS?

### What is the default path for web server logs?


