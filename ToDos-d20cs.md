# feature/DnD5e
## Requirements
+ update Gradle Plugin
+ DnD5e
  + PageFragments: Sheet and Race Abilities (race, race_abilities, class)
  + Character: Belvador the Summoner (character and character_class_level)
  + switch game system
  + show "coming soon" in not supported fragments
  + add splash screen to choose game system at start up
+ automate steps in update test



## ToDos
- manual tests
  - new installation => FIX!!! => GameSystemSelector isn't displayed
    - => display GameSystemSelector
    - => DnD5e contains Belvador
  - update 
    - => display release notes
    - => DnD5e contains Belvador
  - restore database
    - => display nothing
  - existing
    - => DnD5e contains Belvador
- check backup and restore of DnD5e database
- add Firebase events to buttons in GameSystemSelector
- fix typo in 'My good old quaterstaff' in all game systems and all excel and sql files
- update play store description
- update function description on index.html
- Firebase audiences
  - add DnD5e
  - check DnDv35



# feature/firebase_event_for_roll_standard_method
## Requirements



## ToDos
- release



# Know-How
- https://developer.android.com/kotlin/ktx/extensions-list List of KTX extensions
- https://developer.android.com/jetpack/compose
- https://developer.android.com/courses/pathways/compose



# Ideas
- configure Android Studio errors and warnings to 0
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
- PageFragment should know its name
- test if DnDv35 runs with ClasspathScriptResources
- GameSystemSelector
  - describe included books
  - explain preferences
  - get rid of dependency to activity
- check code duplication
