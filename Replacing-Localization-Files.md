# Requirements:
* Text editor of your choice
* [New .locres tool](https://zenhax.com/download/file.php?id=4318&sid=48a744bc75ac9c408033be591eb78998) [from ZenHAX](https://zenhax.com/viewtopic.php?t=1022)

## Extracting the pak and finding localization files:

* [Download QuickBMS](https://aluigi.altervista.org/papers/quickbms.zip) And [script needed for extracting the paks](https://aluigi.altervista.org/bms/unreal_tournament_4.bms) 

* Extract both of them into the same folder. Location doesn't matter.

* Drag and drop **unreal_tournament_4.bms** to **quickbms_4gb_files.exe** 

  * Select **pakchunk0-WindowsNoEditor.pak** located in **STEAM_INSTALL_LOCATION\steamapps\common\Spyro Reignited Trilogy\Falcon\Content\Paks**


## Localization file locations:
  * Falcon/Content/Localization/MenuLocalizations for **UI/Portal Text related text**

  * Falcon/Content/Localization/VoiceLocalizations for **Voice lines**

## 1. Converting .locres files:
Open **new_UE4_.locres_export.exe**, select the file you want to convert. It should generate a new .txt with text included.

## 2. Converting .txt back to .locres:
Open **new_UE4_.locres_import** select .txt file you want to convert. New .locres file with NEW_ will be generated.



## [Create pak file with your modified .locres files](https://github.com/FranklyGD/Spyro-Reignited-Trilogy-Asset-Replacement/wiki/Creating-the-Pak-File)

### 

Terms used in localization: Work in progress

{FD} Jump Button

{@1} {@0} Marks text green