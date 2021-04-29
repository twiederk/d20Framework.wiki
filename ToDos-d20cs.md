# Requirements
## Business
- display icons for classes and races in Character Creator
  + buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- use own Material Design theme in Character Creator

## Technical
+ fix quick wins of code inspection (unused resources, Kotlin findings)
+ replace ClasspathScriptResource with RawScriptResource
- set up funnels to track use of character creator
  + separate game_system_select event in three different events, one for each game system




# ToDos
- send email to mike and ask him to assign images to race for pathfinder
- read codelab: "Jetpack Compose Theming"
- define colors (Color.kt) literally
  Note: When defining colors, we name them "literally", based on the color value, rather than "semantically" e.g. Red500 not primary. This enables us to define multiple themes e.g. another color might be considered primary in dark theme or on a differently styled screen.
- fix RaceScreen preview
- display icons for classes and races in Character Creator
  - display properer image for each race
    - use proper images for all game systems: DnDv35, Pathfinder
    - store images in database (create and update scripts required)
    - fix test in d20fw: DnDv35DatabaseTest.getAllCharacters_loadDataFromRealDatabase_dataLoaded by creating new real database
  - where to load and store the image in the composable
  - loading images takes long, use coil?
- bug ability score increase of Eidolon is not displayed
- add tests for composable
- add tests for framework changes Race.imageId
- add tests for CharacterCreatorViewModel getBitmap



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
- implement DSL for game system


