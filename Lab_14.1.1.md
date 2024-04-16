# IIS Install and Configuration -  Class Activity

## Copy and Start-up WinSrv01-Base.ova VM

1. Download: [https://drive.google.com/file/d/1r7xFvOEYl-TS-F1XVT95TGyaCk2wV9r7/view?usp=sharingLinks to an external site.](https://drive.google.com/file/d/1r7xFvOEYl-TS-F1XVT95TGyaCk2wV9r7/view?usp=sharing) 

2. Open VMware Workstation, navigate to Open WinSrv01-Base1.ova, and import it.

4. Launch VM in VMWare Workstation after checking for Bridged Networking w/ 4G RAM.

5. Login as sec260: 2616



## Install IIS on Windows Server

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





