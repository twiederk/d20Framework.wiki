# feature/DnD5e
## Requirements
+ update Gradle Plugin
- DnD5e
  + PageFragments: Sheet and Race Abilities (race, race_abilities, class)
  + Character: Belvador the Summoner (character and character_class_level)
  + switch game system
  - show "coming soon" in not supported fragments
- configure Android Studio errors and warnings to 0
- automate steps in update test



## ToDos
- show "coming soon" in not supported fragments
  - open CharacterSheetActivity (SectionsPagerAdapter) to suppport CommingSoonFragment
  - find proper name for SectionsPagerAdapter and FragmentStatePagerAdapterFactory
  - add Espresso test for ComingSoonPageFragment
  - add grey background to ComingSoonPageFragment
  - convert SectionsPagerAdapter to Kotlin
- test app update manually
- test if DnDv35 runs with ClasspathScriptResources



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
