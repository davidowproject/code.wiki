#Setting Up a Development Environment

This guide will get you set up to develop your Cordova/Phone Gap app on Windows and deploy on Android. Development on OSX and deployment on iOS will not be covered. I don't have the time for that. 

##Resources

You will need to download a few things before we getting going.

[Estimote Plugin for PhoneGap](https://github.com/evothings/phonegap-estimotebeacons)
(Don't worry, I'll help you download this one later on in the guide.)

[Android SDK Tools](http://dl.google.com/android/installer_r24.0.2-windows.exe)

[Node](http://nodejs.org/)

[Ant](http://apache.petsads.us//ant/binaries/apache-ant-1.9.4-bin.zip)

Java SDK; I'll provide a link later on in the guide, along with more in depth directions on which file to download.

We will also be using Cordova, but it will be installed from the command line later on in the process. 


##Step 1: Node.js

First off, we will install Node. Understanding what Node is and how it works isn't important right now, but if you are curious the website has plenty of docs to help you out. For now, just click the big fancy **INSTALL** button and then run the file once its downloaded. Leave all the settings alone in the setup wizard and let the installer do it's thing. It will prompt you to click **Finish** once its done. 

##Step 2: Android SDK

Download the Android SDK (may take awhile depending on your connection) and then run the file. Again, we can leave all of the default settings intact. Click **Finish** and Android SDK Manager will launch.

We will be installing **Android SDK Platform-Tools**, **Android SDK Build-Tools**, and **Android 4.4.2 (API 19)**

![Selecting Packages](http://i.imgur.com/K2mkEm5.png)

Click the **Install 12 Packages** button, and you will get a screen with Terms and Conditions for each Package. Click each package and accept the terms, but reject the last one which should be Google Glass. We won't be using it.

![ToS](http://i.imgur.com/2xh6t5i.png)

Click **Install** and be patient; this will take some time. 

The progress window will let you know when its finished installing the 11 packages we selected. (We excluded Google Glass, remember?)

![asdkDone](http://i.imgur.com/Qu3KkSm.png)

 You can close both windows now, Android SDK has been installed.

##Java SDK

Start by following this link: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

You will need to accept the licence agreement for Java SDK 8 and the download the proper version.

![Java SDK](http://i.imgur.com/1SIOlDC.png)

Download and run the file, leave all the settings alone, and wait for it to install. It will prompt you to either click **Next Steps** or **Close** when complete. Click **Close** to complete the installation.

##Estimote Cordova/PhoneGap plugin

Follow [this link](https://github.com/evothings/phonegap-estimotebeacons) to the PhoneGap Estimote Plugin page on Github. Use the download link to the right of the page to download a zip file of the repository. 

![GitDL](http://i.imgur.com/b9iy7rg.png)

For now all you need to do with this is extract it somewhere you will remember.

##Apache Ant

This one might be a little tricky.

1. Download the apache-ant-1.9.4.zip file

2. Navigate to your user folder

3. Click on 'Organize' → 'Folder and Search Options' → 'View'

4. Check 'Show hidden files and folders'

5. Locate the folder called **AppData**

6. Create a new folder called **Apache**

7. Extract the zip file to the newly created **Apache** folder

##Path Variables

We are going to set up the path variables now. If you followed the previous directions correctly, and installed everything in the correct locations, this next bit should go smoothly.

Open your start menu, search for 'path', and select 'Edit environment path variables for your account'.

Add a **New User Variable**, name it **ANDROID_HOME** and give it a value of **C:\Program Files(x86)\Android\android-sdk**

Add another **New User Variable**, name it **ANT_HOME** and give it a value of **C:\Users\<user>\AppData\Local\Apache\apache-ant-1.9.4**

Now look down a section to the **System Variables** section. Scroll down the list until you find a variable called **Path**. Double click it to bring up the edit window. Add the following line to the end of the value:

`C:\Users\<user>\AppData\Local\Android\android-sdk\tools;C:\Users\<user>\AppData\Local\Apache\apache-ant-1.9.4\bin`

**BE SURE YOU HAVE REPLACED THE <USER> WITH THE NAME OF YOUR USER FOLDER**