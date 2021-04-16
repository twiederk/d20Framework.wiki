# Requirements
## Business
+ activate EquipmentPageFragment
+ add weapons, armor and goods to DnD5e

## Technical
+ update copyright in AboutActivity
+ Hot fix: return true; instead of try-catch
+ replace RaceAndClassFragment with RaceAndClassComposeFragment
  + order races and classes alphabetically
+ update Koin to 2.2.2
+ update dependencies



# ToDos
- upload and CHECK homepage!!!
- turned requirements into features of version (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Versions.docx)
- move ideas to backlog (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Backlog.docx)
- update last changes (C:\Daten\projects\DnDFramework\Marketing\PressReleases\AndroidMarket)
  - Added weapons, armor and goods of DnD 5e.
  - Use of the latest GUI technology (Jetpack Compose) in character creation race and class screen.
- add effort query (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs.mdb)
- update release plan (C:\Daten\projects\DnDFramework\Marketing\Releaseplan.xlsx)
- add new version statistics (C:\Daten\projects\DnDFramework\Vertrieb\Statistik.xlsx)
- pick requirements for next version



# Know-How



# Ideas
- update Koin to 3.0.1
  - remove Logger.NONE from Application startKoin
- fix quick wins of code inspection (unused resources, Kotlin findings)
- use navigation of Jetsurvey (compose-example) in character creator
- buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
  - use icons for classes and races in Character Creator
- Character Creator
  - display d20cs icon in toolbar
  - remove MessageManager use compose.AlertDialog instead
  - separate view model of RaceAndClassComposeFragment and AbilityScoresComposeFragment
  - move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit
  - implement tests for navigation between different fragments of character creator
  - implement tests to create character from different fragments of character creator
- solve Problem with Compose Espresso Tests
  Problem: createAndroidComposeRule<MyActivity> starts activity before it is possible to modify the Koin module
  Solution 1: Write own ActivityScenarioRule and use it to launch the activity at a specific point.
  - Pro: solution suggested in the official documenation
  - Contra: missing know-how
  Solution 2: Create own JUnit4 rule and execute ist before the createAndroidComposeRule using @Order (see Hilt rule in compose-examples)
  - Pro: implementing own JUnit4 rule might be easier than implementing own ActivityScenario
    @get:Rule(order = 0)
    val koinTestRule = KoinTestRule.create {
      modules(coffeeAppModule)
    }
  - Contra: missing know-how
- jcenter is deprecated
  - Could not find org.asciidoctor:asciidoctor-gradle-plugin:1.5.12


