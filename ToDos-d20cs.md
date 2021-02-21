# feature/DnD5e
## Requirements
+ update Gradle Plugin
+ DnD5e
  + PageFragments: Sheet and Race Abilities (race, race_abilities, class)
  + Character: Belvador the Summoner (character and character_class_level)
  + switch game system
  + show "coming soon" in not supported fragments
  - add splash screen to choose game system at start up
- configure Android Studio errors and warnings to 0
- automate steps in update test



## ToDos
- DnD5e: put all implemented tabs at start and then all ComingSoonPageFragments
- PageFragment should know its name
- Add "splash screen" to choose game system for new installations
  - Describe included books
  - Explain switch game system
  - Explain preferences- configure Android Studio errors and warnings to 0
- update play store description
- update function description on index.html 
- test app update manually



# feature/firebase_event_for_roll_standard_method
## Requirements



## ToDos
- release



# Know-How
- https://developer.android.com/kotlin/ktx/extensions-list List of KTX extensions
- https://developer.android.com/jetpack/compose
- https://developer.android.com/courses/pathways/compose



# Ideas
- SheetPageFragment
  - display number of hit dice
  - display saves next to attributes
  - add Appearance-, Money- and AbilitiesPanel to SheetPageFragment
- use jetpack compose
  - fragments of character creator
  - CombatPanel, CombatEditPanel, SavePanel
- use Dependabot https://github.com/marketplace/dependabot-preview
- replace GameSystemType enum with normal class
- update Fragment handling in CharacterSheetActivity
  - replace deprecated FragmentStatePagerAdapter with FragmentStateAdapter
  - replace ViewPager with ViewPager2
  - use TabLayoutMediator
- open new installation with DnD5e (change PreferenceServiceImpl.java:46)
- test if DnDv35 runs with ClasspathScriptResources
