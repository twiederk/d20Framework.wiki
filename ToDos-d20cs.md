# Requirements
## Business
+ display icons for races in Character Creator
+ use own Material Design theme in Character Creator

## Technical
+ fix quick wins of code inspection (unused resources, Kotlin findings)
+ replace ClasspathScriptResource with RawScriptResource
- set up funnels to track use of character creator
  + separate game_system_select event in three different events, one for each game system




# ToDos
- send Know*How links to OnlineKnowHowList project
- move ideas to backlog (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Backlog.docx)
- add effort query (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs.mdb)
- update release plan (C:\Daten\projects\DnDFramework\Marketing\Releaseplan.xlsx)
- add new version statistics (C:\Daten\projects\DnDFramework\Vertrieb\Statistik.xlsx)
- set up funnels to track use of character creator
- decide which feature to implement next, based on decision table with columns feature, character create, DnD5e
  - features: DnD5e saves, equipment followed by attack, class images, amazon app store



# Know-How
## Jetpack Compose
- Drawing and painting in Jetpack Compose (https://dev.to/tkuenneth/using-shapes-in-jetpack-compose-3ggb)
- https://medium.com/mobile-app-development-publication/loading-image-in-android-jetpack-compose-made-easy-8cb593b26260

## Material Design
- https://material.io/design/color/the-color-system.html#tools-for-picking-colors

## Asset Stores
  - https://www.gamedevmarket.net/
  - https://assetstore.unity.com/?q=pixel&orderBy=1
  - https://www.unrealengine.com/marketplace/en-US/assets?count=20&keywords=pixel&sortBy=relevancy&sortDir=DESC&start=0
  - https://opengameart.org/
  - https://kenney.nl/store
  - https://itch.io/game-assets/tag-pixel-art

## Godot
- Version Control Systems (https://docs.godotengine.org/en/stable/getting_started/workflow/project_setup/version_control_systems.html)
- Test Driven Development in Godot with GUT (Tutorial) (https://www.youtube.com/watch?v=5DrhMiuLRl0)
- Gut (https://github.com/bitwes/Gut)
- Default editor shortcuts (https://docs.godotengine.org/en/stable/getting_started/editor/default_key_mapping.html)
- Joystick Button (https://github.com/Gonkee/Gonkees-Shaders/blob/master/non-shaders/Joystick_Button.gd)
- 10 Things About Godot We Wish We Knew Earlier - Godot Engine Tutorial (https://www.youtube.com/watch?v=UqnwfxaMxBU)
- https://github.com/godotengine/godot-demo-projects



# Ideas
- Fire 7-Tablet (7-Zoll-Display, 32 GB), Schwarz, Mit Werbung
  - minSdk must be 25
  - ClasspathScriptResource doesn't work, replace with RawScriptResource
  - advertisement isn't shown
  - purchase is not possible
- Character Creator
  - can fragments replaces by @Composable screens?
  - remove MessageManager use compose.AlertDialog instead
  - separate view model of RaceAndClassComposeFragment and AbilityScoresComposeFragment
  - move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit
  - display d20cs icon in toolbar
  - where to load and store the image in the composable
  - loading images takes long, use coil?
  - displays race as label on ClassScreen
- BUG: the ability score increase of Eidolon is not displayed in Character Creator
- BUG: DnD5e release notes are shown beginning with version 1.0.0
- implement DSL for game system
- Material Design
  - define colors (Color.kt) literally
    Note: When defining colors, we name them "literally", based on the color value, rather than "semantically" e.g. Red500 not primary. This enables us to define multiple themes e.g. another color might be considered primary in dark theme or on a differently styled screen.
- add image of race selection in character creator to Google play store

