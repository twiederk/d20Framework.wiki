# Requirements
## Business
- display icons for classes and races in Character Creator
  - buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- display d20cs icon in toolbar

## Technical
+ fix quick wins of code inspection (unused resources, Kotlin findings)
- set up funnels to track use of character creator
  - separate game_system_select event in three different events, one for each game system




# ToDos
- display icons for classes and races in Character Creator
  - select a race
  - highlight selected race
  - touching the list of races should not select a race
  - gender selection should not scroll with list of races
  - display properer image for each race
    - store images in database (create and update scripts required)
    - implement CRUD for race.imageId
  - last entry of list is overlapped by navigation
  - where to load and store the image in the composable
- buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- bug ability score increase of Eidolon is not displayed
- add tests for composable
- add tests for framework changes Race.imageId
- add tests for CharacterCreatorViewModel getBitmap



# Know-How
- Drawing and painting in Jetpack Compose (https://dev.to/tkuenneth/using-shapes-in-jetpack-compose-3ggb)


# Ideas
- Fire 7-Tablet (7-Zoll-Display, 32 GB), Schwarz, Mit Werbung
- Character Creator
  - can fragments replaces by @Composable screens?
  - remove MessageManager use compose.AlertDialog instead
  - separate view model of RaceAndClassComposeFragment and AbilityScoresComposeFragment
  - move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit


