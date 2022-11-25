# [PREREQUISITES]
## BASIC
* [FFXIVQuickLauncher](https://github.com/goatcorp/FFXIVQuickLauncher) to access the plugins below:
  * [Penumbra](https://github.com/xivdev/Penumbra) for in-game modding. **See link for installation instructions.**
  * [Orchestrion Plugin](https://github.com/lmcintyre/OrchestrionPlugin) for quickly playing in-game music. Installable via /xlplugins
  * [Sound Filter](https://git.anna.lgbt/ascclemens/SoundFilter) for easily identifying .scd files to be replaced. Installable via /xlplugins
* A .ogg file of your choice. You can use [this](https://github.com/ratikalXIV/scdTutorials/raw/main/replaceMusic/ctbattl1loop.ogg) from this repository. as an example.
* [FFXIVVoicePackCreator](https://github.com/Sebane1/FFXIVVoicePackCreator/releases/tag/v0.0.1.0) For the OGG to SCD converter. 
## ADVANCED
# [BASIC]
## Preparing the mod
1. After you have installed everything in the BASIC section, type in "/penumbra" in the chat window and hit enter to open up the Penumbra settings menu.
![image](https://user-images.githubusercontent.com/10054535/203886401-b0485fce-0ff3-4af5-a02b-dcb3ee3543ac.png)
2. Click the "Mods" tab, go to the "+" symbol at the bottom left to create a new mod. Let's name it "chrono". Hit enter to create it.
![image](https://user-images.githubusercontent.com/10054535/203887332-02f0f416-e271-46f7-b288-eb1bee0f9f73.png)
3. Click on our newly created "chrono" mod in the list and then select the "Edit Mod" tab. Within this tab, click the "Open Mod Directory" button. This will open your file explorer at that directory where you should see two files: default_mod.json and meta.json. No need to worry about these for now.
![image](https://user-images.githubusercontent.com/10054535/203887387-c5b44c2c-64c5-45b3-bb7d-f5363f589519.png)
![image](https://user-images.githubusercontent.com/10054535/203886859-98af000a-1df9-488d-9743-99bac7871cc2.png)
4. Next, right click on an empty space in the folder, go down to "New" then select "Folder". You can name this folder whatever, but for this example, name it "music"
![image](https://user-images.githubusercontent.com/10054535/203887534-7ac4b86f-5525-4114-a3c7-86e7436ce2db.png)
5. Double-click on this folder to open it, and keep it open for now. Our next step will be to convert the ogg file to a file that FFXIV can recognize, an scd.
## Converting the ogg to SCD
1. Download and install [FFXIVVoicePackCreator](https://github.com/Sebane1/FFXIVVoicePackCreator/releases/tag/v0.0.1.0). Once you've extracted it, click on FFXIVVoicePackCreator.exe
2. Go to Tools > Create Standalone SCD
![image](https://user-images.githubusercontent.com/10054535/203888503-465cd2bf-f078-4df2-b13e-1d5fa5f06073.png)
3. For "mediaSelection", click Select and browse to the .ogg file.
4. For "outputSelection", click Select and browse to where you want to save the scd. To make this easier, save it to the same folder we created in the step above. Let's call it "song.scd"
5. For File Type, click the dropdown and select "OGG (Used Strictly For Background Music)"
6. Leave samples as they are for now. Click Generate.
![image](https://user-images.githubusercontent.com/10054535/203888838-806d913d-918b-4c8b-bb77-39dee31ac3fd.png)
7. The app should now be converting your .ogg file to an .scd file to your mod directory. If all goes well, you should see "song.scd" in your "Penumbra\chrono\music\" folder.
8. Now, we will go back to the game and configure our mod to use this .scd file.
## Configuring our mod
1. First things first, MAKE SURE THE MOD IS ENABLED.

![image](https://user-images.githubusercontent.com/10054535/203889350-71511924-9e3e-4386-88fb-9e2d350b10ab.png)
2. Now, click on the Advanced Editing tab, a new window will pop up. You should see our "music\song.scd" in orange text.
![image](https://user-images.githubusercontent.com/10054535/203889503-6ba5ac1c-00f7-4f5a-b65f-44cdaf5fe37f.png)
3. We are now going to use both [Sound Filter](https://git.anna.lgbt/ascclemens/SoundFilter) and [Orchestrion Plugin](https://github.com/lmcintyre/OrchestrionPlugin) to figure out which scd we are going to be replacing.
> Essentially what Penumbra is doing is "redirecting" files in FFXIV. When FFXIV plays a song, it looks toward a certain directory in it's code to load that specific scd file. However, when this mod is properly setup, Penumbra will instead redirect FFXIV to play our file instead.
4. Since this is a battle theme, let's replace some battle music! Open up both Orchestrion (type "/porch" in game) and Sound Filter (type "/soundfilter" in game) and bring them side to side.
# [ADVANCED]
# [TIPS AND TRICKS]