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
- turned requirements into features of version (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Versions.docx)
- send Know*How links to OnlineKnowHowList project
- move ideas to backlog (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Backlog.docx)
- update versions (history.html)
- upload and CHECK homepage!!!
- update last changes (C:\Daten\projects\DnDFramework\Marketing\PressReleases\AndroidMarket)
  - Added weapons, armor and goods of DnD 5e.
  - Use of the latest GUI technology (Jetpack Compose) in character creation race and class screen.
- add effort query (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs.mdb)
- update release plan (C:\Daten\projects\DnDFramework\Marketing\Releaseplan.xlsx)
- add new version statistics (C:\Daten\projects\DnDFramework\Vertrieb\Statistik.xlsx)
- pick requirements for next version



# Know-How
## DnD 5e
- Aidedd Equipment (https://www.aidedd.org/en/rules/equipment/)
- Aidedd Armor (https://www.aidedd.org/en/rules/equipment/armor/=
- Aidedd Weapons (https://www.aidedd.org/en/rules/equipment/weapons/)
- Aidedd Adventuring Gear (https://www.aidedd.org/en/rules/equipment/adventuring-gear/)
- Aidedd Tools (https://www.aidedd.org/en/rules/equipment/tools/)

## Jetpack Compose
- Getting Started with Android Canvas Drawing (https://medium.com/over-engineering/getting-started-with-drawing-on-the-android-canvas-621cf512f4c7)
- Exploring Jetpack Compose Canvas: the power of drawing (https://medium.com/google-developer-experts/exploring-jetpack-compose-canvas-the-power-of-drawing-8cc60815babe)
- Jetpack Compose Catalog (https://www.jetpackcompose.app/)
- Widgets (https://developer.android.com/reference/kotlin/androidx/compose/material/package-summary)
- Gestures (https://developer.android.com/jetpack/compose/gestures)

## Compose for Desktop
- Compose for Desktop (https://www.jetbrains.com/de-de/lp/compose/)
- Getting Started (https://github.com/JetBrains/compose-jb/blob/master/tutorials/Getting_Started/README.md)

## JDBC
- Java JDBC Example Connect to Microsoft Access Database (https://www.codejava.net/java-se/jdbc/java-jdbc-example-connect-to-microsoft-access-database)

## Ascii Art
- Ascii Art Generator (https://patorjk.com/software/taag/#p=display&f=Graffiti&t=Type%20Something%20)

## Godot
- GDScript Basics (https://docs.godotengine.org/en/stable/getting_started/scripting/gdscript/gdscript_basics.html)
- call-down and signal-up

## Koin
- What's next with Koin? — 2.2 & 3.0 releases (https://medium.com/koin-developers/whats-next-with-koin-2-2-3-0-releases-6c5464ae5e3d)
- https://github.com/InsertKoinIO/koin#current-version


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


