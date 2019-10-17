***This guide is work in progress***
Currently there are two ways you can open custom levels, you can either replace in game levels with your own or create your own levels without replacing default maps.

# Content Folder Method

Simply use the default Content folder in the Unreal Editor.

# Plugin Name
Plugin names for the levels can be found at **Falcon/Plugins/Levels**

![](https://github.com/FranklyGD/Spyro-Reignited-Trilogy-Asset-Replacement/blob/master/Wiki%20Images/levels-folder.PNG?raw=true)

In this guide I'm going to replace **LS101_ArtisansHome**

1. Create a plugin named LS101_ArtisansHome ([How to](https://github.com/FranklyGD/Spyro-Reignited-Trilogy-Asset-Replacement/wiki/Replicating-the-Game-Structure))

2. On Unreal create a **Maps** folder in your plugin's folder

3. Create a level in **Maps** folder and call it **LS101_Art01**

**Excluding BuiltData** If you did everything right it should look like this:
![](https://github.com/FranklyGD/Spyro-Reignited-Trilogy-Asset-Replacement/blob/master/Wiki%20Images/maps-folder-structure.PNG?raw=true)

In LS101_ArtisansHome folder you can create any folder you want for your Materials, Sounds, Models, Textures, Blueprints

[If you have no idea how to make in Unreal Engine 4 refer to the official documentation written by Epic Games or use the channel #blueprint-mapping-research Discord channel in Mod the Draagon server](https://docs.unrealengine.com/en-US/Engine/QuickStart/index.html)

Once you **Build** your map your next step is [Creating the Pak File](https://github.com/FranklyGD/Spyro-Reignited-Trilogy-Asset-Replacement/wiki/Creating-the-Pak-File)


# Loading Levels

[Use console injector to load the custom map you created](https://docs.google.com/document/d/1ls08FMu6mK_CpvhX-Lf6NbujuPubnI0dJPX8oIv1u3k/edit?usp=sharing)