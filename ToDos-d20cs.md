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
- display icons for classes and races in Character Creator
  - https://www.aidedd.org/dnd-builder/index.php?l=1
  - Basic Codelab - MainActivity
  - Alfred Sisley - https://developer.android.com/codelabs/jetpack-compose-layouts?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fcompose%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fjetpack-compose-layouts#2
- buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- can fragments replaces by @Composable screens?
- fix back button



# Know-How



# Ideas
- Fire 7-Tablet (7-Zoll-Display, 32 GB), Schwarz, Mit Werbung
- Ability Score Increase
  - INSERT INTO ability VALUES ( 1, '+2 Constitution, +2 Wisdom, -2 Charisma', 'Dwarves are both tough and wise, but also a bit gruff.', 0, 'Ability' );
  - INSERT INTO ability VALUES ( 226, 'Ability Adjustment (+2 Con, -2 Cha)', '+2 Constitution, -2 Charisma', 1, 'Ability' );
  - INSERT INTO ability VALUES ( 1, 'Ability Score Increase (Human)', 'Your ability scores each increase by 1.', 0, 'Ability' );
  - INSERT INTO ability VALUES ( 12, 'Ability Score Increase (Elf)', 'Your Dexterity score increases by 2.', 0, 'Ability' );


