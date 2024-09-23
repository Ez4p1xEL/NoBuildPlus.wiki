## Introduction  
This plugin aims to provide a simple way to manage the flags of each world.  
Therefore, it only provides the protection to the certain worlds, but not the area!  
  
**Residence** and **Dominion** are supported for NoBuildPlus.  
Anything happened in the area created by them will not be affected by NBP.  
  
## Steps  
### **Installation**  
You need to download NoBuildPlus.jar from SpigotMC  
and move it into the folder 'plugins' where is located in your server folder.  
After that, start your server!  
  
**Enable the world at NoBuildPlus**  
Before setting up the flags, you need to add the world you want to manage at NoBuildPlus.  
Therefore, the plugin will start protect the world you want.  
Execute the command: **/nbp add <world>**  
  
**Setting the flags of world**  
If you want to adjust whether should NoBuildPlus protect with the flag.  
There are 3 ways for you to manage.  
***Reminders: True equals to ALLOW, False equals to PREVENT  
  
1. In game command  
  - Execute the command: **/nbp flag <world> <flag> <true/false>**  
  - Done!  
  - If you need to see the flag list, you may check the description in wiki OR use **/nbp flag list** to see.  
  
2. In game menu  
  - Execute the command: **/nbp open <world>**  
  - You may adjust the flag through left clicking the icon in the menu.  
  - Done!
  - GUI is only supported above Minecraft 1.15.2.  
  - You need to remove the language file and let it generates by itself when you need to update the plugin file.  
  
3. In YAML  
  - open worlds.yml in folder plugins/NoBuildPlus  
  - change the boolean value to what you want.  
  - After saving the changes, you need to reload the file by executing **/nbp reload**  
  - Done!  
  
**Others: Adjusting the flags**  
NoBuildPlus has provided the customizable settings for each of the flags.
You may go flags.yml to see the options you are able to change.  
Reminder: ***Do not change the value of slot unless you know what are you going to do!***  
You may add some items, blocks or mobs value into the list of the flag.  
  
**Others: Adjusting the global settings**  
NoBuildPlus has provided the customizable global settings for you to create the worlds in convenient way.  
You may change the boolean of flags so you may not need to adjust them again after creating a new world.  
All of them are in settings.yml!  
  
**Others: Changing the bypass permission for each world**  
NoBuildPlus has allowed you to change the permission node for each of the world.  
You may go worlds.yml and change the node.  
  
**Others: Editing the text of deny message**  
NoBuildPlus has allowed you to change the text of the deny message for each of the world.  
Therefore, the players can receive different messages in different worlds.  
Of course, if you do not need it, you may just remove the line of deny-message or set the option to false in config.yml  
Editing the text in worlds.yml

