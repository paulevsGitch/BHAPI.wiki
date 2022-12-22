# Basic Setup

To start making a mod for BHAPI you can use a simple [basic mod template](https://github.com/paulevsGitch/BHAPI-Mod-Template)

So, to start mod making you need to follow these steps:
1. Make a folder for your mod
2. Download template from github using browser or `/git clone` command and place it into that folder
3. Replace modid with your mod id in these files:
- gradle.properties
- fabric.mod.json
4. Rename modid folder in src/main/resources/assets/ to your mod id
5. Update bhapi_version in gradle.properties if necessary (BHAPI version, can be version number like 1.0.0 or commit name like fb1f351)
6. Update mappings in gradle.properties if necessary (BH Mappings version, can be version number like 1.0.0 or commit name like 9e4003b)
7. Update information in fabric.mod.json:
- Replace Mod Name with your mod name
- Replace Mod Description with your mod description
- Fill authors list
- Fill contact list (link to your mod issue tracker and sources, if mod is closed source - remove sources entry)
- Replace Your License with your license
- Change "depends" if necessary (for example you can specify BHAPI version. BHAPI use <major>.<minor>.<bugfix> naming scheme, so it is suggested to use ">=0.1.0" for it)
8. Replace mod icon in src/main/resources/assets/<your_mod_id>/icon.png with your mod icon
9. Open Command Line/Terminal and execute command `gradle genSources idea` (or `gradle genSources eclipse` if you are using eclipse)

If all steps are done correctly then setup is done and you can start coding, just open the project in your IDE.

<br>

You can see how other mods implement their file structure:
- [BHCreative](https://github.com/paulevsGitch/BHCreative)