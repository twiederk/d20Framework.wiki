# Requirements
## Business
- display icons for classes and races in Character Creator
  - buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- display d20cs icon in toolbar

## Technical
+ fix quick wins of code inspection (unused resources, Kotlin findings)
- remove MessageManager use compose.AlertDialog instead
- separate view model of RaceAndClassComposeFragment and AbilityScoresComposeFragment
- move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit
- set up funnels to track use of character creator



# ToDos
- Ability Score Increase
  - Name: "Ability Score Increase (Con +2, Cha -2)"
  - Description: "Constitution +2, Charisma +2"
  - Pathfinder
    - INSERT INTO ability VALUES ( 1, '+2 Constitution, +2 Wisdom, -2 Charisma', 'Dwarves are both tough and wise, but also a bit gruff.', 0, 'Ability' );
  - DnDv35
    - INSERT INTO ability VALUES ( 226, 'Ability Adjustment (+2 Con, -2 Cha)', '+2 Constitution, -2 Charisma', 1, 'Ability' );
  - convert ability score increase in all game systems (excel) to same format (create and update scripts required)
- display icons for classes and races in Character Creator
  - select a race
  - highlight selected race
  - touching the list of races should not select a race
  - gender selection should not scroll with list of races
  - display properer image for each race
    - store images in database (create and update scripts required)
  - last entry of list is overlapped by navigation
- buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- can fragments replaces by @Composable screens?
- fix back button



# Know-How
- Drawing and painting in Jetpack Compose (https://dev.to/tkuenneth/using-shapes-in-jetpack-compose-3ggb)


# Ideas
- Fire 7-Tablet (7-Zoll-Display, 32 GB), Schwarz, Mit Werbung


