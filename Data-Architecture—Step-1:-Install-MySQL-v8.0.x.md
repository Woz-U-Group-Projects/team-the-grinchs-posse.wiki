## Install MySQL v8.0.x

**by Robert Hieger**

The data architecture for this project went through no less than 7 iterations, as flaws were ironed out.
Because the procedure involves multiple technologies and layers of complexity, I thought it wise to
document the process I followed here for the rest of the team. Installing MySQL&apos;s most recent
release is Step 1. Here I document how to install the server on Windows and MacOS. Unix and Linux variants
of the server would have similar install processes, but are beyond the scope of this documentation, as there
are plenty of excellent tutorials covering install procedures for these platforms.

---

### I. How to Install and Configure MySQL Server Engine on Windows

Because we are using the **Sequelize ORM** for object relational modeling of the database, and **MySQL v8.x**
has a new authentication protocol based on SSH that it does not support, special care is needed to tell
the **MySQL** installer to use the older **MySQL** native authentication protocol. I will cover installation
on both **Windows** and **MacOS** due to our heterogenous development environment.

**If you are using a Mac, you can skip to
[Section II](#ii-how-to-install-and-configure-mysql-server-engine-on-macos), which explains installation
on a Mac.**

Head to the downloads page for the current Community Edition Server for Windows:

[Version 8.x Windows Installer](https://dev.mysql.com/downloads/windows/installer/8.0.html)

Here you will see the download options shown in Fig. 1-1 below.

![MySQL Windows Installer Download Page](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/00c515ca7aee11cfc95b9e628d4b46a53b8a6639/Screen%20Shot%202019-04-07%20at%2012.40.42%20PM.png)
**Fig. 1-1: MySQL Windows Download Page**

The downloads page gives you 2 options. The top one is a web-based installer. Probably this one is best
suited to users with a speedy internet connection. The full download is over 320MB. The second option is
a full MSI (Microsoft Installer) of the entire package, weighing in currently at 324.3MB.  

I would recommend using the second option as install will likely proceed at least somewhat faster. And
in the final analysis, you can always delete the MSI after you perform the installation.

1.  **Run the installer.** You will be presented with several installation options. For our purposes, it
is best to select the **Developer Default** installation option, as shown in Fig. 1-2.

![Choosing Installation Options on Windows](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/166ac17b0f688f1abde6793c460359c887c0f29f/Screen%20Shot%202019-04-07%20at%201.10.16%20PM.png)
**Fig 1-2: Choosing MySQL Install Option** 

2. **Required Dependencies.** Depending on the software installed on your system, you might see the
dialog box shown in Fig. 1-3. Here, if you are using a 64-bit version (x64) of Windows, you will need
to choose the top Visual C++ Redistributable package. If you are using a 32-bit version of Windows,
you will need to select the bottom Visual C++ Redistributable package.

![Install necessary Visual C++ Redistributable Dependency](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/c8bea0e8f5c09603f393aa6c590ae6bd2073b82e/Screen%20Shot%202019-04-07%20at%201.17.21%20PM.png)
**Fig. 1-3: Installing Visual C++ Redistributable**

3. After following the directions in the installer, at the completion of installation, you will see the
dialog box shown in Fig. 1-4. Here you choose configuration options. You should make sure your configuration
options look like those below. **NOTE THE WARNING ICON NEXT TO Port Number:** This warning is there only
for the source of this screenshot because that port number was used on thee system in question. It therefore
had to be changed to another number. If you have not installed MySQL before, you should not see this icon.

![Configuration options](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/82a477260a60257acef0c865bf4eee30e04512f2/Screen%20Shot%202019-04-07%20at%201.32.47%20PM.png) 
**Fig. 1-4: Setting Configuration Options**

4. On the next dialog box shown in Fig. 1-5, you are given the option of which authentication protocol to use
with MySQL. Due to incompatibilities with **Sequelize*, **make sure** to select **Use Legacy Authentication
Method (Retain MySQL 5.x Compatibility).

![Authentication protocol selection screen.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/3d318c819057f02e6d61e4b23273978add5c752e/Screen%20Shot%202019-04-07%20at%202.16.53%20PM.png)
**Fig 1-5: Selection of Authentication Protocol**

5. On the next dialog box of importance, shown in Fig. 1-6, you will see a name chosen by default for the
service that Windows will run at startup to launch the MySQL server. If you prefer to manually start the
server only when you need it, simply uncheck the checkbox that says **Start the MySQL Server at
System Startup.**

![System Service dialog box](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/72e4abd51b6d57f20ffe8b108173e301b0a2ddde/Screen%20Shot%202019-04-07%20at%203.40.02%20PM.png)
**Fig. 1-6: Decide Whether MySQL will launch at system startup**

6. The next dialog box, shown in Fig. 1-7, is where you apply the configuration for the MySQL
installation. None of the radio buttons need be selected. You can simply click on the **Execute** button.

![Apply MySQL configuration.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/5b4de09848b8740e7c37371218350beb3a27087a/Screen%20Shot%202019-04-07%20at%208.14.58%20PM.png)
**Fig. 1-7:  Apply MySQL configuration**

7. As seen in Fig. 1-8 below, after you press the **Execute** button, the installer proceeds through all
the steps of the configuration button, and finally you should click the **Finish** button shown below.

![Click the Finish button.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/510db2fda12569875cafe52905af707e4962ccf8/Screen%20Shot%202019-04-07%20at%2010.07.46%20PM.png)
**Fig. 1-8: Click the Finish button**

8. In the next dialog, as shown in Fig. 1-9, you should click the **Next** button.

![Dialog box with NEXT button.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/ce0608ba2adf1fb1d0cf9a5e14199a6d60b40e65/Screen%20Shot%202019-04-07%20at%2010.15.13%20PM.png)
**Fig. 1-9: Click the Next Button**

9. The final dialog box, shown in Fig. 1-10, gives you the option to launch the MySQL Workbench, if you
selected it for install during the installation process. If you don't wish to launch the Workbench,
simply deselect the checkbox for that option. Finally, click the Finish button, which completes the
installation of the MySQL Engine.

![Click the Finish button.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/d615d7ea8128612d756dc7d404adfbcc7d2349f3/Screen%20Shot%202019-04-07%20at%2011.35.30%20PM.png)
**Fig. 1-10: Click the Finish Button**

##### Optional But Highly Recommended: Install MySQL Shell

The new MySQL Shell is a versatile replacement for the CLI. The shell, is, itself, a CLI, but a far more
feature-rich CLI, including support for JavaScript-based interaction with MySQL data, integration with NoSQL
document-based data such as that found in MongoDB, effectively giving the best of both worlds of
relational database tables and document-based data models.

On Windows, installation of the Shell is an option at install time and if selected, will be installed
along with the rest of the selected installation options.

Fig.1-11 below shows login to a MySQL session using the new MySQL Shell on MacOS. The appearance of the shell
will be quite similar on Windows.

![MySQL Shell showing login.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/fbd350405f31e5894aa4bca7a21f6135ea2b018d/Screen%20Shot%202019-04-08%20at%2012.08.16%20AM.png)
**Fig. 1-11: MySQL Shell login and switch from JS to SQL mode**

---

### II. How to Install and Configure MySQL Server Engine on MacOS

Head to the downloads page for the current Community Edition Server for MacOS:

[Version 8.x MacOS DMG Installer](https://dev.mysql.com/downloads/mysql/)  
**NOTE: The web site will automatically detect that you are using MacOS and select that for you in
the dropdown menu as shown in Fig. 2-1.**

![MacOS DMG Installer Selection Screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/81c57438d0d7c9bde69c552388c660ad8dca7b74/Screen%20Shot%202019-04-08%20at%2012.22.58%20AM.png)
**Fig. 2-1: Choose MacOS installation for MySQL**

I would recommend using the first installer, the DMG installer, rather than the TAR archives that follow.
When you click the download button for the DMG installer, you will be routed to the signup page shown in
Fig. 2-2.

![MySQL User Signup Page.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/e2a6ca016ccc8af0f66ea06c1dd9311a874cc855/Screen%20Shot%202019-04-08%20at%2012.37.35%20AM.png)  
**Fig. 2-2: MySQL User Signup/Download**

1. **Login, Signup or Just Download DMG Installer.** As Fig. 2-2 shows, you are given the option to log
into your existing Oracle Web account, create one, or if you prefer not to make that decision at this
time, you may click on the **No thanks, just start my download** link.

2. **Double Click DMG Installer, then Double Click Install Package.** You will find the DMG archive
Installer in your *Downloads* folder. Once you have double clicked this, your archive will be
verified and you will see the folder with the PKG installer shown in Fig 2-3 below. Double Click the
PKG file to launch the installer package.

![MacOS PKG Installer for MySQL](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/4ed122a19dc1215a251821ccc650f45ae04dc8a6/Screen%20Shot%202019-04-08%20at%2012.55.24%20AM.png)
**Fig. 2-3: Double Click PKG Installer to launch MySQL Installer**

3. **Click Continue to Check if Install is Possible.** Click the continue button shown in Fig. 2-4, and
the installer will check that MySQL can be installed on your system.

![Click on Check to continue.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/c35a1513aee959282daae329053e2acfea69e7ce/Screen%20Shot%202019-04-08%20at%206.19.05%20PM.png)
**Fig. 2-4: Click Check to continue**

4. **Click Install.** After a couple of confirmation dialog boxes that ask you to agree to the license,
you will be presented with the dialog box below in Fig. 2-5, where you click the Install button to begin
the installation.

![Screenshot of Install dialog box.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/b1ae1f2be0e39fd3299e8d93b06703ddf1627d96/Screen%20Shot%202019-04-08%20at%206.26.58%20PM.png)
**Fig. 2-5: Click the Install button**

**NOTE:** From this point forward, because I already have MySQL installed on my machine, I have used
screen shots from this [video tutorial](https://www.youtube.com/watch?v=GCgkEHrMnaE).

After clicking Install, you will see the progress indicator shown in Fig. 2-6 below.

![Preparing to Install](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/d3dda3e8bee0d79bd9597538889d4d990d0d8f04/Screen%20Shot%202019-04-08%20at%206.48.53%20PM.png)
**Fig. 2-6: Preparing to Install&hellip;**

5. **Enter your password.** Your user name should appear in the dialog box as shown in Fig. 2-7. You should
enter your password and click the **Install Software** button. The installer will then commence install of
the MySQL server to your Mac.

![Enter Password and click Install Software](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/1d51c72b8372e072b273009f8cca9f4a849449e8/Screen%20Shot%202019-04-08%20at%207.22.04%20PM.png)
**Fig. 2-7: Enter password and click Install Software**

After you click **Install Software**, you will eventually see the progress indicator shown in Fig. 2-8.

![Writing files...](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/85e29db7b6e3b7d7932609514d2a9cda8684ecec/Screen%20Shot%202019-04-08%20at%2010.26.06%20PM.png)
**Fig. 2-8: Writing files&hellip;**

6. **Select Use Legacy Password Encryption.** Upon completion of installation, you will see the dialog
box shown in Fig. 2-9. **This is the most important step of the installation. In order for MySQL 8.0.x
to work with Sequelize, you _must_ select the Use Legacy Password Encryption, _unlike_ shown in the
Figure below.** Then click the next button to proceed to the **Next** dialog box.

![Configuration dialog box](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/e403bdfd3c345f197c54da41074ce91f3a5f3822/Screen%20Shot%202019-04-08%20at%2010.35.42%20PM.png)
**Fig. 2-9: Choose configuration options**

7. **Enter Password for Root User.** As shown in Fig. 2-10, enter the password of your choice, then
click the **Finish** button.

![Enter Password for Root User](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/3daad152020a8b0c02c4406183d6360064bbe597/Screen%20Shot%202019-04-09%20at%2012.02.12%20AM.png) 
**Fig. 2-10: Enter password for root user**

8. **Enter Password to Authorize System Changes.** The next dialog box, shown in Fig. 2-11, informs you
that the installer wants to make changes, and asks for your password. Enter your MacOS user password
to authorize, and click the **OK** button.

![Installer wants to make changes.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/b83c67bdd4cd40fc71424361dd89858faa81832e/Screen%20Shot%202019-04-09%20at%2012.41.35%20AM.png)
**Fig. 2-11: Installer wants to make changes.**

After you click the **OK** button, you will see the dialog with the progress indicator shown
in Fig. 2-12.

![Configuration Progress Indicator.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/fd61d293dcf140fa500efe342e6e264aca77757c/Screen%20Shot%202019-04-09%20at%2012.49.05%20AM.png)
**Fig 2-12: Performing initial database setup&hellip;**

9. **Click Close Button.** If you encounter no errors, when the database setup completes, you will see
the dialog in Fig. 2-13, which informs you that the installation completed successfully. You may then
click the **Close** button.

![Click Close Button](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/020f9c5f09d13ba3b857527ef69fade4d98dc643/Screen%20Shot%202019-04-09%20at%2012.56.07%20AM.png)
**Fig. 2-13: Click Close button**

10. **Click Move to Trash.** You will next see the dialog box in Fig. 2-14, that gives you the option
to move the installer to the trash. As you are not likely to need it again and it can always be
downloaded again, click the **Move to Trash** button.

![Move to trash dialog box.](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/blob/020f9c5f09d13ba3b857527ef69fade4d98dc643/Screen%20Shot%202019-04-09%20at%2012.56.07%20AM.png)
**Fig. 2-14: Move to trash**

**You have now successfully installed MySQL Server v8.0.x.**

#### Optional But Highly Recommended Install&mdash;MySQL Shell

On MacOS, the **MySQL Shell** is a separate DMG installer, which may be found
[here](https://dev.mysql.com/downloads/shell/). The install process is roughly
the same as for the MySQL Server.

Exploration of how the MySQL Shell works is beyond the scope of this documentation. If you
are interested in using it, there are numerous tutorials on the web which can bring you up
to speed on the basics.

**You can now click the link below to proceed to Step 2.**

---

[Proceed to Step 2](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/wiki/Data-Architecture%E2%80%94Step-2:-Install-Dependencies) | 
[Return to Wiki Home](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/wiki)
