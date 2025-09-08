> ### **NoBuildPlus**

The plugin has been released at [SpigotMC](https://www.spigotmc.org/resources/nobuildplus.101815/), [MCBBS](https://www.mcbbs.net/thread-1335807-1-1.html), [GitHub](https://github.com/Ez4p1xEL/NoBuildPlus) and [Gitee](https://gitee.com/Ez4p1xEL/NoBuildPlus). 

Also, this plugin is using [bStats](https://bstats.org/plugin/bukkit/NoBuildPlus/15126) and update checker by spigotmc.

My Discord server: [Join me](https://discord.gg/UJNAGjuyhS)

* **NOTE: MY ENGLISH IS NOT GOOD. PLEASE DO NOT MIND. THANKS!**


***

> ### **Commands**

* _**These may not be the latest commands. Please check the plugin at spigotmc!**_

aliase: nbp
/NoBuildPlus help View help.  
/NoBuildPlus list View enable worlds list.  
/NoBuildPlus add <world> Add world to the list.  
/NoBuildPlus remove <world> Remove world from the list.  
/NoBuildPlus clear Clear the list.  
/NoBuildPlus flag <world> <flag> <state> Set the state for the flag of the world.  
/NoBuildPlus flag list View flags list.  
/NoBuildPlus setspawn Set spawn location of current world. (for flag: voidtp)  
/NoBuildPlus tp Teleport to the spawn of current world.  
/NoBuildPlus reload Reload the configuration.   

The Tab Completer is supported from v1.2.8

***

> ### **Permissions**

* _**These may not be the latest permissions. Please check the plugin at spigotmc!**_

nobuildplus.use To use the commands  
nobuildplus.bypass Bypass the flags settings (You can change it for your world)  

***

> ### **Flags List**

* _**The following flags may not include the latest flag. You should check the spigotmc for flags list.**_
* _**The below flags list are only to tell you what they do.**_

NOTICE: true = allow to use. false = prevent to use.

| Flag | Description | Default | Note |
| :-----: | :----: | :----: | :----: |
| break | Block Destroying | false | No |
| build | Block Placing | false | No |
| use | Block Using | true | Such as workbench, furnace, enchanted table |
| container | Using the Containers (chest) | false | No |
| move | Moving | true | Removed at v1.2.8 |
| mob-damage | Take Damage to the Mob | true | No |
| mob-explode | Explosion by the Mob | false | No |
| pvp | Taking Damage with Other Players | false | No |
| shoot | Player Shooting Arrow | true | It only work at player |
| tnt | TNT explosion | false | Still take damage |
| tnt-damage | TNT Explosion Damage | false | Still explode |
| frame | Frame Interaction/Placing/Breaking | false | Set include-glow-frame (in flags.yml) to TRUE if your minecraft server version is higher than 1.17 |
| bed | Interaction with Bed | false | No |
| voidtp | Teleporting to the Spawn Location when Falling into the Void | false | You need to set the spawn loc. See [Commands](https://github.com/Ez4p1xEL/NoBuildPlus/wiki#commands) |
| villager | Interact with Villager | false | No |
| command | Command Executing | true | No |
| chat | Chatting | true | No |
| leaf-decay | Leaf Decaying | true | No |
| melt | Block Melting | true | Such as ice, packed_ice, snow |
| fall-damage | Fall Damage | true |  |
| armorstand | Armor Stand Interaction | false | No |
| farmbreak | Farm Stepping | false | No |
| ride | Ride on entity | true | You need to add entity at flags.yml |
| painting | Painting Destroying | true | No |
| bucket-place | Liquid Bucket Placing | false | No |
| bucket-fill | Bucket Filling Liquid | false | No |
| boat | Boat Damaging/Riding/Placing | false | No |
| button | Button Interacting | true | You can do this at "use" |
| door-interact | Door Interacting | true | You can do this at "use" |
| lever | Lever Interacting | true | You can do this at "use" |
| trapdoor-interact | Trapdoor Interacting | true | You can do this at "use" |
| fencegate-interact | Fence Gate Interacting | true | You can do this at "use" |
| drop-item | Item Dropping by Player | true | No |
| egg-throw | Egg throwing | true | No |
| snowball-throw | Snowball throwing | true | No |
| water-spread | Water Spreading | true | No |
| lava-spread | Lava Spreading | true | No |
| fly | Player Flying | false | No |
| teleport | Player Teleporting | true | Player can't teleport in / teleported to that world if it is false |
| mob-spawn | Mob Spawning | true | No |
| minecart | Minecart Placing | true | No |
| item-pickup | Item Picking Up by Player | true | No |
| potion | Potion Throwing and Drinking by Player | true | No |
| bonemeal | Bone Meal Using on Blocks | true | No |
| elytra | Gliding from Using Elytra | false | No |
| nether | Nether Portal Creation | true | No |
| coral-decay | Coral Decaying | true | No |
| fire-spawn | Fire Spawning | false | No |
| sign-edit | Sign Text Editing | false | No |
| dye | Sheep Wool Deing | false | No |
| piston | Piston Triggering | true | No |
| ice-form | Ice Formation | true | No |
| hook | Hooking Others with Fishing Rod | false | No |
| fish | Fishing | true | No |
| crystal | Ender Crystal Interacting | false | No |
| flower-pot | Flower Pot Interacting | true | No |
| books-interact | Chiseled Bookshelf Interacting | true | No |
| hunger | Players Being Hungry | true | No |
| berries | Players Harvesting Glow Berries | true | No |
| craft | Players Crafting | true | No |
| heal | Players healing | true | No |
| turtle-egg | Players Stepping on Turtle Eggs | false | No |
| lightning | Lightning | true | you can remove fire from lightning without preventing lightning in flags.yml |
| tnt-prime | TNT Priming | true | No |
| pressure-plate | Pressure Plate Interacting | true | No |
| fire-spread | Fire Spreading and Damaging Blocks | true | No |
***

> ### **bStats**

![](https://bstats.org/signatures/bukkit/nobuildplus.svg)