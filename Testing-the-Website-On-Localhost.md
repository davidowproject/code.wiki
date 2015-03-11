In order to properly test the website, you will need to be running it on your localhost. There are a couple different ways to go about doing this, but the easiest and fastest method to set up is http-server.

1. Start by opening up PowerShell.

2. Run the command `npm install -g http-server`. This will install the package http-server in your global directory so that you can use it on any project.

3. Once the package has finished installing, we will need to navigate to where the index.html file is stored for our project.

4. Use the command `cd` to move through your folders until you reach **Documents\GitHub\code\spa cordova project\spaCordovaApp\www**. If you accidentally enter the wrong folder, you can use the command `cd ..` to go back one folder. You can also use the TAB key to auto complete the folder name you are typing. Pressing TAB multiple times will cycle through all the folders in the folder that you are currently in.

5. Once you have reached the correct folder, run the command `http-server`.  If it worked, you should see a line saying "Starting up http-server, serving ./ on: http://0.0.0.0:8080". You can now switch to your web browser and go to **localhost:8080**. Here you should see the main page for the app. 

Happy testing!