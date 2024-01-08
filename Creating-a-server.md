Creating a server is another great feature of rcon++ and one that RCON-UE allows! Doing it in RCON-UE requires a bit more effort.

## Creating the server object

First, you need to create a new blueprint class that inherits from RconServer.

![image](https://github.com/Jaskowicz1/RCONUE/assets/46899449/d6f2742b-ed82-4c2f-9591-0c635e2e1d32)

You can call this whatever you like, just make sure you can remember it! For this tutorial, we'll name ours "CustomServer".

![image](https://github.com/Jaskowicz1/RCONUE/assets/46899449/74a4b785-7187-4fd6-965f-0266467ce317)

## Setting up the commands

From here, you want to open the new blueprint you just made, hover over the left where it says "Functions (1 OVERRIDABLE)" and click "Override". You now want to override the "On Client Command" function.

![image](https://github.com/Jaskowicz1/RCONUE/assets/46899449/c976663c-639a-4a9b-bdac-afa90db400e8)

Now, we're going to make a simple command here that will give a special response for "/test" and then a generic response for anything else! Thanks to Unreal, we can just use a switch for this.

![image](https://github.com/Jaskowicz1/RCONUE/assets/46899449/5864c768-aba2-430f-a005-2029e1092f79)

Now that you've created a simple command, it's time to start the server!

## Starting the server

The process here is very similar to starting a client, you simply just need to construct the object you just made and call "Start Server"!

![image](https://github.com/Jaskowicz1/RCONUE/assets/46899449/fc73baeb-a99a-4e44-a7ce-2e4ac291fa04)

**You should note that the password CAN NOT be empty, there has to be a password.**

From here, we can now connect to it from an external source and see that the connection was successfuly and doing "/test" gave us our custom answer and "/help" gave us the generic answer!