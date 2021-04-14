# Requirements
## Business
+ activate EquipmentPageFragment
+ add weapons, armor and goods to DnD5e

## Technical
+ update copyright in AboutActivity
+ Hot fix: return true; instead of try-catch
- replace RaceAndClassFragment with RaceAndClassComposeFragment
  + order races and classes alphabetically
  - does the MessageManager constructor need a reference to context?
- update Koin to current version




# ToDos
- remove MessageManager use compose.AlertDialog instead
- bug: CharacterCreateViewModel isn't reset after character creation, even classes of other game systems are reused!!!
- implement AbstarctCharacterCreatorComposeFragment to reuse functions OR use extended functions
- delete RaceAndClassFragment, fragment_race_and_class.xml
- convert view stack tests to compose tests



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

# JDBC
- Java JDBC Example Connect to Microsoft Access Database (https://www.codejava.net/java-se/jdbc/java-jdbc-example-connect-to-microsoft-access-database)

# Ascii Art
- Ascii Art Generator (https://patorjk.com/software/taag/#p=display&f=Graffiti&t=Type%20Something%20)



# Ideas
- use navigation of Jetsurvey (compose-example) in character creator
- buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
  - use icons for classes and races in Character Creator
- Character Creator
  - display d20cs icon in toolbar
  - separate view model of RaceAndClassComposeFragment and AbilityScoresComposeFragment
  - hide bottom navigation if scrolled to end of content


