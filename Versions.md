# Versions

| Version | Date | Effort | Features |
|--:|--:|--:|---|
|4.10.0|20.02.2022|38|* Added spells for Dungeon & Dragons 5th edition.<br>* Bug fix: Fixed proficiency bonus calculation for character level 4, 8, 12, 16 and 20.|
|4.9.x|20.12.2021|24|* Added saves for Dungeon & Dragons 5th edition.<br>* Bug fix: contain only weapons with positive weight in starter packs.|
|4.8.0|17.11.2021|15|* Added class selection screen to character creator.|
|4.7.0|19.10.2021|15|* Added creation of weapon attacks to character creator.<br>* Bug fix: Fixed race images of DnD5e.<br>* Added compose navigation to character creator.<br>* Updated target version to 31 (Android 12).|
|4.6.0|21.09.2021|11|* Added weapon attack to DnD5e.<br>* Use DSL for character creation in tests.<br>* Removed dependency to jcenter and asciidoc.<br>* Updated to Koin 3.1.2.|
|4.5.0|30.08.2021|58|* Added screen for equipment selection to character creation.|
|4.4.0|04.05.2021|25|* Added images for races in Character Creator.<br>* Added own Material Design theme in Character Creator.<br>* Replace ClasspathScriptResource with RawScriptResource, because ClasspathScriptResources caused problems on Amazon Fire tablet.|
|4.3.0|16.04.2021|21|* Added weapons, armor and goods of Dungeons & Dragons 5th edition.<br>* Use of the latest GUI technology (Jetpack Compose) in character creation race and class screen.|
|4.2.0|06.04.2021|25|* Added feats of DnD5e.<br>* Added ability modifier display to character creation ability screen.<br>* Added Jetpack Compose in character creation ability screen.|
|4.1.0|17.03.2021|26|* Added class abilities to DnD5e.|
|4.0.0|27.02.2021|42|* Added DnD5e.<br>* Updated Gradle Plugin.<br>* Automated steps in update test.|
|3.5.0|25.01.2021|30|* Added screen for rolling the ability scores when creating characters|
|3.4.0|03.01.2021|5|* Added flat-footed and touch armor to combat|
|3.3.1|30.12.2020|7|* Increased font size on skill tab to improve readability|
|3.3.0|05.12.2020|15|* Added races of Advanced Race Guide to Pathfinder|
|3.2.0|09.11.2020|9|* Support app bundles to save storage space|
|3.1.7|29.10.2020|2|* Bug fix: Fixed access to external storage on Android 10+|
|3.1.6|27.10.2020|16|* Bug fix: Fixed the crash when the character sheet was retrieved from the background|
|3.1.5|10.10.2020|25|* Support Android 11 and requires at least Android 8; Added note to join open source project; Prepared app for new content of Pathfinder and DnD 5e; Bug fix: Fixed height of release notes dialog; |
|3.1.4|24.09.2020|29|* Bug fix: Fixed crash on opening character sheet on Android 6. Use latest version of d20framework containing SQLite support|
|3.1.2|02.09.2020|11|* Bug fix: Fixed crash in spell slots tab|
|3.1.1|12.08.2020|19|* Added character import to premium version. Bug fix: Fixed app crash if app was resumed from background|
|3.x.0|24.07.2020|40|* Added advertisement to app (character list, character sheet, administration menu); Added premium version containing unlimited number of characters and remove of banner ad; Added promo codes for existing users to get premium version for free|
|2.12.3|16.05.2020|11|* Bug fix: Fixed menu option to create a weapon/armor/good in administration;Bug fix: Fixed layout of edit class levels dialog;Bug fix: Fixed app crash if a thumbnail image was missing;Bug fix: Fixed app crash if a spell was added more than once to a spell list|
|2.12.2|02.05.2020|152|* Added favorite action buttons to create an attack or a note;Bug fix. Fixed text color of spell name in spell description;Bug fix. Fixed display of dialogs in task manager|
|2.11.3|02.01.2015|13|* Bug fix: Fixed missing result of die roll, if many dice were rolled;Bug fix: Fixes width of edit field, if number had many digits;Bug fix: Fixed crash, if number of damage dice was zero;Bug fix: Fixed position of saves for character with long class name|
|2.11.2|26.09.2014|10|* Bug fix: Fixed missing icon in action bar to export equipment;Bug fix: Fixed missing result of die roll on high density devices;Bug fix: Fixed unreadable labels on buttons on high density devices;|
|2.11.1|17.09.2014|17|* Bug fix: Fixed missing spells slots of max spell level of spell list;Bug fix: Fixed spell slots lower then min level of spell list;Bug fix: Fixed modifying spell list abilities created before version 2.11.0;Bug fix: Fixed saving of skills, including negative modifiers;|
|2.11.0|27.07.2014|138|* Added spell preparation. Added two new tabs Known Spells and Spell Slots. Added search field to add/remove equipment mask. Added Immediate and Swift action to casting time. Bug Fix. Fixed bug when adding extra points received by an extra feat ability of a class.|
|2.10.0|27.12.2013|66|* Added creation of spells, Added creation of spell lists and assign spells to them, Added creation of spell ablities to assign spell lists to them. By assigning spell abilities to a race or class you can assign your own spell lists with your own spells to your character, Added search to all administration menus, Bug fix: Fixed calculation of CMD, Bug fix: Fixed import of masterwork items, Bug fix: Fixed adding skills to classes in skill administration.|
|2.9.0|26.09.2013|41|* Added export and import of weapons, armor and goods; Reduced memory requirements to improve stability if app is running in background|
|2.8.0|23.06.2013|47|* Added export and import of characters; Display skills in one line on 7 inch devices; Bug Fix: App crashed by assigning spell ability to a class or race in administration; Bug Fix: Display bonuses with two digits on buttons correctly|
|2.7.0|17.04.2013|40|* Added Backup & Restore to/from File (SD Card); Bug Fix: Fixed display of misc modifier buttons in edit skill mask on phones; Bug Fix: Fixed removing an item while adding a new one to the equipment list; Bug Fix: Allow negative values for misc attack and damage modifier; Pathfinder: Bug Fix: Fixed base attack bonus of Rogue from good to average|
|2.6.x|24.02.2013|39|* Added misc modifier for attack and damage rolls, Support Backup & Restore for Android, Save data if dialog is closed by touching outside of it, Bugfix: Amazon Kindle: Images couldn't be added, Bugfix: Platinum coins weren't saved, Bugfix: Pathfinder: Wizard and Sorcerer couldn't be edited in class administration, Bugfix: Thumbnails weren't scaled correct in character list|
|2.5.0|03.02.2013|55|* Advanced Player's Guide|
|2.4.0|22.12.2012|85|* Tablet Optimization, DnDv35: Description of goods added|
|2.3.0|23.09.2012|36|* Markable Spells, XP Tables, CMB & CMD|
|2.2.0|20.05.2012|114|* Attack and Damage Rolls|
|2.1.0|11.03.2012|35|* Markable Abilities|
|2.0.x|19.02.2012|81|* Pathfinder, No German Version|
|1.21.0|25.11.2011|61|* Spells|
|1.20.0|31.10.2011|44|* Backgroundcolor, Simplify Ability Administration.|
|1.19.x|17.09.2011|66|* Class Ability Administration, Grapple Score, Skill reference description; Bug Fix: Image Problem|
|1.18.0|01.05.2011|45|* Character Class Abilities|
|1.17.0|20.03.2011|29|* Masterwork Items|
|1.16.0|07.02.2011|39|* Note Section, External Storage Support|
|1.15.0|25.10.2010|29|* Custom Races; Custom Abilities|
|1.14.0|25.09.2010|44|* Racial Traits, Waitanimation, GameSystem|
|1.13.0|23.08.2010|12|* Goods|
|1.12.x|08.08.2010|24|* Armor; Bug Fix: Image Bug|
|1.11.x|19.07.2010|28|* Weapons; Bug Fix: Item Description|
|1.10.0|16.05.2010|13|* Magic Weapons and Armor|
|1.9.0|11.04.2010|44|* Equipment|
|1.8.0|07.03.2010|25|* Character Class Administration|
|1.7.0|13.02.2010|51|* Prestige classes|
|1.6.0|31.12.2009|18|* Feat Administration|
|1.5.0|27.11.2009|42|* Skill Administration|
|1.4.0|23.10.2009|20|* Money|
|1.3.0|04.10.2009|43|* Feats|
|1.2.0|06.09.2009|22|* Saves|
|1.1.0|20.08.2009|45|* Skills|
|1.0.0|19.07.2009|39|* Character sheet with images|
|0.4.0|16.05.2009|30||
|0.3.0|02.05.2009|21||
|0.2.0|10.04.2009|36||
|0.1.0|23.03.2009|11||




