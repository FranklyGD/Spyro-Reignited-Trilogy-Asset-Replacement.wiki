# Requirements:
* [Wwiseutils](https://github.com/hpxro7/wwiseutil/releases) **Download wwiseutil-gui.exe**
* A player that play .wem or .ogg sounds 

  * [Foobar2000](https://www.foobar2000.org/) with [vgmstream](https://github.com/losnoco/vgmstream/releases) is recommended. 

  * Download **foo_input_vgmstream.fb2k-component** from GitHub releases page
[and use this guide to install the component](https://wiki.hydrogenaud.io/index.php?title=Foobar2000:How_to_install_a_component)
* [Audiokinetic Wwise](https://www.audiokinetic.com/download/) (Needed for converting your sound files back to .wem)
* [.BNK extractor - bnkextr.exe](https://github.com/eXpl0it3r/bnkextr/releases) (optional **use WWiseutils GUI**)

# Work in progress sound indexing sheet:
Feel free to add comments to undiscovered ones.

https://docs.google.com/spreadsheets/d/1GpFxvt7E2eYGw-9fZ7xk63wQ89TdLnQDB2QbTzdaaZo/edit#gid=1427572063


## Extracting the pak and finding sound files:
* Extract pakchunk0-WindowsNoEditor.pak and navigate to Falcon/Content/WwiseAudio/Windows/ to find every .wem and .bnk file used in the game

* [Download QuickBMS](https://aluigi.altervista.org/papers/quickbms.zip) And [script needed for extracting the paks](https://aluigi.altervista.org/bms/unreal_tournament_4.bms) 

* Extract both of them into the same folder. Location doesn't matter.

* Drag and drop **unreal_tournament_4.bms** to **quickbms_4gb_files.exe** 

  * Select **pakchunk0-WindowsNoEditor.pak** located in **STEAM_INSTALL_LOCATION\steamapps\common\Spyro Reignited Trilogy\Falcon\Content\Paks**

##  Extracting soundbanks (.bnk)
  * Use Wwiseutil GUI's extract function to extract them.

  * Alternatively Drag and drop the .bnk you want to extract to bnkextr.exe

## How to find specific sound file:

**Currently there is no a way to find a specific sound file you want** however .bnk files are named in a way that allows you generalize the sound you want. **SFX_Spyro_Bank.bnk** for example contains Spyro's sound effects.

extracting .bnk files doesn't yield file names so you have to listen and find the sound you want to replace. [You can check sound list for discovered sounds and add your own discoveries](https://docs.google.com/spreadsheets/d/1GpFxvt7E2eYGw-9fZ7xk63wQ89TdLnQDB2QbTzdaaZo/edit#gid=1427572063)

## How to listen the sound files you just extracted:
* Use Foobar 2000 with vgmstream to eliminate the need to convert .wem files to .ogg **Currently the easiest method**

or
* Use wem2ogg and revorb to convert .wem to .ogg than use a player that supports .ogg

## Converting your sounds back to .wem format for import
Guide will be added but for now watch this video for converting wem files 
https://www.youtube.com/watch?v=39Oeb4GvxEc


## Replacing the sounds
Open the .bnk file you want to change sounds using Wwiseutils.
Select the sound you want to replace and click replace button, select the .wem file you just converted. After you finished  replacing all the sounds, click Save to save it as .bnk file. [Now create the pak file](https://github.com/FranklyGD/Spyro-Reignited-Trilogy-Asset-Replacement/wiki/Creating-the-Pak-File)
![](https://github.com/hpxro7/wwiseutil/raw/master/assets/screenshot.PNG?raw=true)