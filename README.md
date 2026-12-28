# Installing and Deploying Hackazon

## Objective

Install and deploy Hackazon, a deliberately vulnerable web application from Rapid7, on a Windows computer using WAMP Server (Apache, PHP, and MySQL). The goal is a working local lab target for later web application security testing.

## Skills Learned

- Downloading and extracting source code from a GitHub repository
- Installing and configuring a LAMP-style stack (Apache, PHP, MySQL) on Windows with WAMP Server
- Editing Apache configuration (httpd.conf) and enabling required modules
- Creating a MySQL database and user with least-privilege grants
- Completing a web-based application installation wizard
- Troubleshooting setup problems and choosing a working platform

## Tools Used

- Microsoft Edge (web browser)
- GitHub (source code repository)
- SourceForge (WAMP Server distribution)
- WAMP Server 2.5 (Apache 2.4.9, MySQL 5.6.17, PHP 5.5.12)
- Windows File Explorer and Notepad
- MySQL command-line console
- Hackazon (Rapid7 vulnerable web application)

## Steps

### Part 1: Downloading the Hackazon Source Code

**Step 1: Opening a web browser and navigating to the GitHub repository.** I opened a browser, entered the Hackazon repository URL, and confirmed I was on the correct page.

![Ref 1: Blank browser new tab before navigating to GitHub](images/ref1.png)
*Ref 1: Blank browser new tab before navigating to GitHub*

![Ref 2: Hackazon repository page on GitHub](images/ref2.png)
*Ref 2: Hackazon repository page on GitHub*

**Step 2: Clicking the green "Code" button.** I opened the Code dropdown to access the download options.

![Ref 3: Code dropdown on the Hackazon repository](images/ref3.png)
*Ref 3: Code dropdown on the Hackazon repository*

**Step 3: Clicking the "Download ZIP" option.** I selected Download ZIP to get the source code as an archive.

![Ref 4: Download ZIP selected and download started](images/ref4.png)
*Ref 4: Download ZIP selected and download started*

**Step 4: Waiting for the download to complete.** I watched the browser download progress bar until the file finished.

![Ref 5: Browser download panel showing hackazon-master.zip](images/ref5.png)
*Ref 5: Browser download panel showing hackazon-master.zip*

**Step 5: Locating the downloaded ZIP file.** The file was saved to the Downloads folder as hackazon-master.zip.

![Ref 6: hackazon-master.zip in the Downloads folder](images/ref6.png)
*Ref 6: hackazon-master.zip in the Downloads folder*

**Step 6: Extracting the ZIP file.** I used Extract All and followed the Extraction Wizard.

![Ref 7: Extraction Wizard in progress](images/ref7.png)
*Ref 7: Extraction Wizard in progress*

**Step 7: Moving the extracted files to the C: drive.** I placed the Hackazon folder in C:\home so the application runs from a known path.

![Ref 8: hackazon folder inside C:\home](images/ref8.png)
*Ref 8: hackazon folder inside C:\home*

### Part 2: Downloading and Installing WAMP Server

**Step 8: Downloading WAMP Server.** I opened the WAMP Server download page and started the download process.

![Ref 9: WAMP Server home page](images/ref9.png)
*Ref 9: WAMP Server home page*

**Step 9: Selecting the correct WAMP Server version.** I reviewed the list of available WAMP Server versions on the download page.

![Ref 10: WAMP Server 64-bit and 32-bit version options](images/ref10.png)
*Ref 10: WAMP Server 64-bit and 32-bit version options*

**Step 10: Searching for WAMP Server.** I searched SourceForge for WampServer to find the official project page.

![Ref 11: SourceForge WampServer project page](images/ref11.png)
*Ref 11: SourceForge WampServer project page*

![Ref 12: SourceForge search dropdown showing WampServer](images/ref12.png)
*Ref 12: SourceForge search dropdown showing WampServer*

**Step 11: Clicking the WAMP Server link.** I opened the WampServer project under Open Source Projects.

![Ref 13: WampServer project page with the Download button](images/ref13.png)
*Ref 13: WampServer project page with the Download button*

**Step 12: Clicking the "Files" link.** I opened the Files section, which lists the installers.

![Ref 14: WampServer Files page](images/ref14.png)
*Ref 14: WampServer Files page*

**Step 13: Selecting the correct WAMP Server installer.** I opened the WampServer 2 folder, then WampServer 2.5, and chose the installer matching my system architecture.

![Ref 15: WampServer 2 folder on SourceForge](images/ref15.png)
*Ref 15: WampServer 2 folder on SourceForge*

![Ref 16: WampServer 2.5 installer list](images/ref16.png)
*Ref 16: WampServer 2.5 installer list*

**Step 14: Downloading the WAMP Server installer.** I downloaded the 64-bit wampserver2.5-Apache-2.4.9-Mysql-5.6.17-php5.5.12-64b.exe file.

![Ref 17: WampServer 2.5 installer download](images/ref17.png)
*Ref 17: WampServer 2.5 installer download*

**Step 15: Running the WAMP Server installer.** I ran the installer from the Downloads folder and started the Setup Wizard.

![Ref 18: Installer file in the Downloads folder](images/ref18.png)
*Ref 18: Installer file in the Downloads folder*

![Ref 19: WampServer 2 Setup Wizard welcome screen](images/ref19.png)
*Ref 19: WampServer 2 Setup Wizard welcome screen*

**Step 16: Accepting the license agreement.** I read the license and selected "I accept the agreement."

![Ref 20: License agreement screen with I accept selected](images/ref20.png)
*Ref 20: License agreement screen with I accept selected*

**Step 17: Selecting the installation location.** I kept the default location, C:\wamp.

![Ref 21: Destination folder set to C:\wamp](images/ref21.png)
*Ref 21: Destination folder set to C:\wamp*

**Step 18: Selecting additional tasks.** I selected the option to create a desktop shortcut.

![Ref 22: Additional tasks with Create a Desktop icon checked](images/ref22.png)
*Ref 22: Additional tasks with Create a Desktop icon checked*

**Step 19: Clicking the Install button.** I started the installation after reviewing the settings.

![Ref 23: Ready to Install screen](images/ref23.png)
*Ref 23: Ready to Install screen*

**Step 20: Completing the installation.** The installer extracted the files, and I clicked Finish when it completed.

![Ref 24: Installer extracting files](images/ref24.png)
*Ref 24: Installer extracting files*

### Part 3: Configuring WAMP Server and Hackazon

**Step 21: Opening the WAMP Server menu.** I opened hidden icons in the system tray and clicked the WAMP Server icon.

![Ref 25: Hidden system tray icons showing WAMP Server](images/ref25.png)
*Ref 25: Hidden system tray icons showing WAMP Server*

![Ref 26: WAMP Server menu showing Server Online](images/ref26.png)
*Ref 26: WAMP Server menu showing Server Online*

**Step 22: Enabling the rewrite module.** I opened Apache > Apache modules and checked rewrite_module. Hackazon needs this module.

![Ref 27: Apache modules list with rewrite_module checked](images/ref27.png)
*Ref 27: Apache modules list with rewrite_module checked*

**Step 23: Modifying the httpd.conf file.** I opened C:\wamp\bin\apache\apache2.4.9\conf\httpd.conf and changed DocumentRoot and the Directory path to c:/home/hackazon/web/.

![Ref 28: httpd.conf open in Notepad with DocumentRoot set to the Hackazon web folder](images/ref28.png)
*Ref 28: httpd.conf open in Notepad with DocumentRoot set to the Hackazon web folder*

**Step 24: Renaming the db.sample.php file.** I renamed db.sample.php to db.php in C:\home\hackazon\assets\config so the application uses its settings.

![Ref 29: config folder with db.sample.php renamed to db.php](images/ref29.png)
*Ref 29: config folder with db.sample.php renamed to db.php*

**Step 25: Creating the Hackazon database.** I opened the MySQL console and created the hackazon database. I then granted the hackazon user access to it.

![Ref 30: MySQL console showing create database and GRANT commands](images/ref30.png)
*Ref 30: MySQL console showing create database and GRANT commands*

**Step 26: Restarting WAMP Server.** I selected Restart All Services from the WAMP menu so the configuration changes took effect.

![Ref 31: WAMP menu with Restart All Services selected](images/ref31.png)
*Ref 31: WAMP menu with Restart All Services selected*

**Step 27: Running the Hackazon installation wizard.** I opened http://localhost/ and completed the wizard in four stages.

![Ref 32: Hackazon installation wizard, Admin Credentials step](images/ref32.png)
*Ref 32: Hackazon installation wizard, Admin Credentials step*

![Ref 33: Hackazon installation wizard, DB Settings step](images/ref33.png)
*Ref 33: Hackazon installation wizard, DB Settings step*

![Ref 34: Hackazon installation wizard, Email Settings step](images/ref34.png)
*Ref 34: Hackazon installation wizard, Email Settings step*

![Ref 35: Hackazon installation wizard, Confirmation step](images/ref35.png)
*Ref 35: Hackazon installation wizard, Confirmation step*

![Ref 36: Hackazon home page running on localhost](images/ref36.png)
*Ref 36: Hackazon home page running on localhost*

## Lessons Learned

I first tried to install Hackazon on Linux. After about 12 hours of troubleshooting, I switched to Windows with WAMP Server and the install succeeded. The main lesson is to choose a platform that fits the application's requirements before spending time on setup. I also learned that asking for help and sharing what worked helped classmates who were stuck on the same problems.
