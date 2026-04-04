# Deprecated
This is for older versions of MinecraftTogether before V3. This will be rewritten at a future point in time.

-----------------------------------------------------------------------------------------------------------------------------------------

Before you use MinecraftTogether, there is a couple things to do or keep in mind to prevent errors from occurring.

### Server Management

SKIP IF YOU ARE USING SERVER SETUP WIZARD, THAT SHOULD ALREADY BE SETTING UP SERVERS CORRECTLY (CREATE AN ISSUE IF NOT)

If you want to start a server or add one, you need a .bat or .sh to start it. This allows you to customize some of the properties that you start the server with, like how much ram you allocate to it or if you want it to be entirely terminal-based. Here is an example that should work with both .bat and .sh, use .bat if you are on windows and .sh if you are on a different platform.

`java -Xmx4G -jar server.jar nogui`

This line allocates 4 gigabytes of ram and starts the server.jar file. If server.jar is not accurately pointing to your server file, change it. For example, if your main server jar is named minecraft-server-1.19.2 or something, just replace server.jar with minecraft-server-1.19.2.jar. If you are not on windows and getting an issue with it not starting up, it might be that it doesn't know to start it through bash. Use this line at the top of the file, right above the line we just put in.

`#! /bin/bash`

That should tell the program to start it using bash and then the .sh will run correctly.

### Tunneler

If you are having issues pointing to the tunneler, it might be because you are trying to select the tunneler directly. MinecraftTogether requires a .bat or .sh so it can be compatible with both stuff like PlayIt.gg and ngrok. If you are using ngrok, add the path to ngrok in place of ngrok.exe and replace the port number if you need to which should be 25565 if it is default. The example assumes you are putting this file in the same folder as the ngrok file and you haven't changed the port number. COPY ONLY THE CODE, NOT THE ngrok: PART

ngrok: `ngrok.exe tcp 25565`

If you are on windows and using an executable tunneler like PlayIt.gg, use this .bat code. Of course, this assumes the .bat is in the same folder as the tunneler. Change the name of the exe if necessary.

executable tunneler windows: `start playit-0.9.3-signed.exe`

If you are on linux or mac, follow those instructions and use this line instead in a .sh.

executable tunneler linux/mac: `./playit-0.9.3`

### Still Not Working?

If your server is still not working and even the server setup wizard failed you, this should help you.

There are two main problems that the server could be happening. Lets go over the first one, java version mismatch.

Some servers require older or newer versions of java, and you might not have the right version for the server. When you start it, it should give you an error about the java version. If it's too fast, put pause for windows or read for linux/mac a line after your java line to pause the program after it is done. See what version it is, and either go install it and modify your start file to point to the right java. Search up where to find the java file on your computer and just put the directory in your start file like this:

`"C:\poopy\blahblah\javaversionthing\java.exe" -Xmx4G -jar server.jar"`

If you didn't have java installed, you should just be able to put `java` instead of the long directory if you just have one version of java you just installed.

Now for the other problem, mod issues.

If you are running a forge or fabric server, this one can come up pretty commonly. Look at the errors the server generates for a mod name that could be causing errors. Take the mod out that is being mentioned in errors and see if that helps. If it doesn't, check if there is a mod dependency you haven't installed.