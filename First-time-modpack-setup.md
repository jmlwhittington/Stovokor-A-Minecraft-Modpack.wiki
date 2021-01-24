## 1. Mess around with options before doing anything else
> ### BetterFps Options
> 1. Open up a File Explorer window (_Start_ key>_File Explorer_), type _%AppData%_ into the address bar, open the modpack folder, open the _mods_ folder, and double click _BetterFps-1.4.8.jar_.
> 2. In the new window that has opened, click _Test Algorithms_. Wait a moment for the test to complete, then take note of which algorithm the bottom button offers to change you to (_Change algorithm to X_). Click _Benchmark Again_, and do this at least four more times, taking note of the algorithm on the button each time.
> 3. If the same one appears at least three times, close out of the _BetterFps Installer_ window, and change the algorithm in the Minecraft options. If you get a variety of algorithms, run the test five more times and take your pick from the algorithms with the lowest ms.
> 4. Click _Done_.
> ### Music & Sounds
> 1. Change the _Master Volume_ to a level you are comfortable with. You may wish to change this again later in game.
> 2. You also have the option to tweak other sound levels in this menu. You may do so, but this is up to your personal preferences.
> 3. You may also _Show Subtitles_ in this menu if you wish, which displays the name of sounds occurring around you at the bottom right of the screen. This has a fairly large range in-game, but can help identify things you may not recognize.
> ### Video Settings
> 1. Adjust _Render Distance_, if you wish. It is not advisable to go above _16 Far_, but the default _12 Normal+_ may also be too much, depending on your computer and/or personal preferences. If this is the case, do not go below _8 Normal_.
> 2. Adjust _Max Framerate_, if you wish. You may experience frame skipping if you put it on _VSync_. It is by default on _Unlimited_, but I have found I have high CPU temperatures if it is too high and frame skipping if it is too low, so I try to do some decent framerate above my monitor's refresh rate (most are 60, so 90 worked fine for me).
> 3. Adjust _Animations_ if your computer is lower end. You can turn off specific animations, or lower the particle levels. You may not discover any issues until in-game.
> 4. _Show FPS_, inside of the _Other_ menu, if you wish.
> 5. There is not much else to tweak here, other than _Shaders_ if you wish (see _Optional: Shaders_ at the bottom of this page). I do not recommend doing so unless you have a higher end computer and have explored shaders a bit already.
> 6. If you encounter any issues with lag, contact the modpack author. Other video settings may be possibly tweaked to assist you in running the modpack. Everything else should operate within the parameters of the author's wishes and default capabilities of your computer.
> ### Controls
> I do not recommend tweaking anything in here until after you've played with the modpack for a little bit. If you wish to, however, based on prior experience, you may do so. Contacting the modpack author can assist you with figuring out a better layout, if you would like the assistance.
> ### The rest of the Options menu
> It is not recommended you tweak anything else in the _Options_ menu, unless you wish to use Minecraft in another language (which will still limit you, as the grand majority of mods are not translated). That being said, changing anything else **should** (keyword) not break the modpack or prevent enjoyment on the official multiplayer server. If you do in fact break anything or find issues however, you may wish to contact the modpack author or check the Discord server for the default options and relevant config files again.
> ### Mod options
> **DO NOT**, and I repeat, **DO NOT** touch anything _Config_ wise in the _Mods_ menu. Changes here will **ABSOLUTELY** break the modpack's compatibility with the official multiplayer server. You may not notice anything immediately, but there will be consequences on your end, up to and including crashes to desktop.
> ### Restart the game
> If you edited anything, it is advised you restart your game at this point. Click _Quit Game_ on the main menu, and relaunch the game from the launcher.
## 2. Add the official multiplayer server to the multiplayer menu
> 1. Click _Multiplayer_ on the main menu.
> 2. Click _Add Server_.
> 3. Change the _Server Name_ to _Stovokor_.
> 4. Enter the _Server Address_ from the Discord server or other official source.
> 5. Click _Done_.
> 6. Join when ready.
> 7. Once logged in, you will need to authenticate your username. Type in "/auth register [password]" with [password] replaced with a password of your choosing. Then, type "/auth login [password]" to log in. You will need to do this every time you log in, but it protects your account an extra level.
> 8. Make sure to grab the starting items at the inn nearby.
> 9. Be warned you cannot build within the bounds of the starting area. You will have to go farther out. Press _E_ and click the map icon at the top left of the screen to see if you are within a claimed chunk, such as the starting area. See _FTB Utilities_ below for more info.
> 10. Report all issues in the official Discord server or to the modpack author. You can also ask questions this way, as well as find the wikis for each mod in the server to learn more on your own.
## 3. A few important mod setups
> ### VoxelMap
> 1. To access the map menu, hit the _M_ key.
> 2. In the VoxelMap menu, click _Waypoints_ at the bottom left of the screen.
> 3. Click _Options_ at the bottom of the screen. You may turn on _Deathpoints_ here if you wish (which creates a waypoint at the location of death whenever you die), or tweak the _Max Distance_ for waypoints if you find there to be too much clutter on the screen while playing.
> 4. Click _Done_, and then click it again on the next screen.
> 5. Click _Options_ near the bottom right of the screen.
> 6. From here, you may tweak the _Location_ of the map on the screen (top right is recommended due to GUI elements from other mods), _Square Map_ (versus circular), _In-game Waypoints_ (_Signs_ is default), _Size_ (_Large_ is default), or _Minimap Rotation_ (presented as _options.minimap.rotation, and affects whether north is always aligned with the top or the map rotates with your orientation in-game). You may also _Hide Minimap_ from this menu, if you ever need to for some reason.
> 7. Click _Radar_. From here, you may tweak whether other players are presented on the map, how they're presented, and if mobs (hostile or passive) appear. It is not recommended you turn on hostile or passive mob radar, as it will not only increase CPU load on your computer, but also clutter the map intensely.
> 8. It is not recommended you tweak other minimap options, as it may lag your computer or interfere with enjoyment of the modpack. If you do decide to play around, you may contact the modpack author or check the Discord server for default minimap options.
> ### Better Foliage
> 1. Press the _F8_ key.
> 2. It should auto-detect, but if it doesn't, change _nVidia GPU_ to _false_ if you do not have an nVidia GPU (AMD would be the most obvious other GPU brand, but Intel integrated graphics are also a thing...albeit not recommended for running a modpack like this). If you did have to tweak this option, scroll down to _Reeds_, click it, and click _Biome List_. If _Ocean_ is not _false_, you will have to reset your biome list. This is not a major problem and you can still play without doing so, but contact the modpack author for more assistance if this is the case.
> 3. Do not tweak anything else here without first consulting the modpack author. Doing so may increase lag on your computer by a major amount.
> 4. You may sometimes see errors in chat saying something did not render properly. Do not report these unless they are constant.
> ### CustomSkinLoader
> If you would like to use a custom skin not hosted by the official Mojang servers, you can go to [Ely.by](https://ely.by/) and create an account there. Unfortunately, the name of the account has to match the name you are using in-game. If you are unable to create an account under the name you are using, please contact the modpack author for more options.

> Once you have made an account, you can go to their [skins database](https://ely.by/skins) and browse to your heart's content. Once you find one you like, you only need to click the checkmark at the top left of the image to select it. If you decide you want to use a skin from another source, you can browse anywhere on the Internet and go to [add skin](https://ely.by/skins/add) to upload it there and click the checkmark to the left of the image to select it.

> After choosing a skin, make sure to test it out in-game. It should work properly, but if you have any issues, please contact the modpack author.
> ### FTB Utilities
> The two most important features of this mod for you: teams and chunk claiming.
> 1. Press _E_, then click the red/blue/green person icons at the top left of the screen.
> 2. Here, you can make your own team, which is necessary for claiming chunks and allowing others to access your claimed chunks.
> 3. Once you have done this, exit out of this menu and press _E_ again.
> 4. Click the map icon at the top left of the screen. Here, you can claim chunks once you have made your team. Click on any chunk visible to protect it from sky to bedrock, and right click it to unclaim it. You can do this for up to 100 chunks by default, but if you wish to request more, contact the modpack author.
> 5. You can also use this mod to keep chunks loaded while you are online (it stops working when you log out, but reactivates every time you come back on until you tell it not to). This allows certain processes to run, such as crops growing or machines running, even while you are away from them. To do this, stand in the chunk you wish to keep loaded, and type "/chunks load" into chat to load the chunk you are standing in, if you have it claimed. To unload it, type "chunks unload" into chat to unload the chunk you are standing in. You can see which chunks are loaded through the same menu you use to claim and unclaim them by hovering over them to see if they are loaded or not. Be warned, your chunks are subject to being unloaded by the admin team if you are abusing this.
> 6. While other players should not be able to hurt your animals in your chunks, they may still be able to capture them with animal nets, and other monsters can still harm them. You want to take care to prevent access to your animals, but this is still no excuse for others to abuse this. I will ban people for abusing this.
> GraveStone Mod
> When you die, you will drop a gravestone. This will hold all of your items, except for those in backpacks from the Wearable Backpacks mod, which will spill out on the ground around you (the price to pay for an extra inventory). Only you can break the gravestone, and it never disappears. If you die in lava or something else dangerous, you will however want to remove anything that destroys the blocks around the gravestone, or they may be destroyed upon breaking it.
> HWYLA/WAILA
> You will notice a box at the top of the screen when you are looking at blocks and entities, telling you what they are and other information about them if available. To turn this on of off, press _Backspace_. To allow it to display liquids or turn this off, press _Insert_.
> Spice of Life: Carrot Edition
> You will now see a gold outline around shanks on the hunger bar, showing your saturation, which is a measure of how full you are before your hunger starts going down. Behind the hunger bar, you will see a crosshatch gray pattern that fills up over time. This is exhaustion, which is how long before saturation or hunger decreases through certain activities. You can also see how much food will restore hunger by hovering over it.
> One of the starting items is a book tied to this mod that will show you how many foods you have eaten. It is worth noting, you can raise your health by eating enough new foods that restore enough hunger, up to 10 more hearts for a total of 20! Be warned though: this will reset every time you die.
> ### Dynamic Sword Skills
> One of the items you start with is a skill orb of basic technique. Once used, this allows you to lock on to mobs by pressing the _X_ key, and switch targets by pressing the _Z_ key. Other skills will be unlocked over time, through quests at the starting area.
> ### Quark
> You will notice a box appear to the left of the toolbar to show how much you have of the item you are currently holding is in your inventory in total. You will also see them appear for arrows, and armor durability when it is damaged to the right of the toolbar. Hovering over a weapon will show its attack damage and speed.
> There are also new inventory icons, such as depositing to chests, sorting, extracting from chests, etc. One of these is a trash can for deleting items, which appears to the bottom right of your inventory. It appears slightly off to the right inside of the JEI interface, so just keep this in mind.
> ### Any mod with new dimensions (Twilight Forest and the Betweenlands are huge on this, maybe not as much Galacticraft, Fossils and Archeology Revival, and the Aether)
> You are probably going to want to manually turn down your own _View Distance_ if you are experiencing framerate drops in these dimensions, at least while in them. Twilight Forest has a weird bug where your framerate will drop in heavily forested areas even if it has been fine for a while. You can press F3 + A to reload all chunks you are currently seeing to fix it.
> ### Galacticraft
> Once you have flown in a rocket to another planet, you will be in third person. Press F5 twice to fix this and go back into first person.
> ### Aether
> If you die going into the Aether, you should still spawn near the start of it. I have no clue how to correct this, but it is rare. 
> If a message pops up about a buggy intro and it spawns you in a weird tower area, just climb the tower and go through the portal. This feature is disabled, but it still gets through sometimes the first time going in.
> ### Minecolonies
> You must be 1000 blocks away from spawn to build a colony, and 600 blocks away from other colonies. This should not be a major issue.
> ### Any pet/mount/farm animal/etc.
> Please, name tag your animals to make sure they never disappear. I am not responsible for this. You can make name tags with string and leather, and you can make string with hemp fiber which can be grown. You will need an anvil to put a name on a name tag, but these are all easily obtainable items.
> Zoo & Wild Animals Rebuilt
> You may see an update box at the top right of the screen for this mod. Ignore it. They chose to remove capability for add-ons to it with newer versions, and they do not have any new features worth it in the new versions to offset the add-ons.

## Optional: Shaders
> If you would like to mess around with shaders, this is totally okay! This will not interfere with anything other than maybe default shaders in the Twilight Forest and Betweenlands mods. If you experience issues with those or any other mods, contact the modpack author for assistance. There are multiple ways around some of these issues.

> To install a shader, download the file from whatever official source you can find (be sure to stay safe on the Internet!), then go to the _Video Settings_ in the _Options_ menu. Click _Shaders_, then click _Shaders Folder_ at the bottom of the screen. Drag the shader _.rar_ file into the folder that appears, then close it. Make sure you are in the main menu, as this process may freeze Minecraft otherwise. Click the shader you installed inside of the menu from here, and wait a moment. If it takes any longer than a few minutes, you may wish to forcibly close out of Minecraft. If this happens again, your computer may not be able to support the shader you have chosen. From here, you can tweak _Shader Options_ and other options here in the main _Shaders_ menu, if you know what you are doing.

> If the shader produces lag, the modpack author will unfortunately not be able to help out, as Minecraft and Java are finicky beasts. Your computer may be higher end, but shaders may still fight you, so use at your own risk!