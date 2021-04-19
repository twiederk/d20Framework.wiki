# Requirements
## Business
- display icons for classes and races in Character Creator
  - buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- display d20cs icon in toolbar

## Technical
- fix quick wins of code inspection (unused resources, Kotlin findings)
- remove MessageManager use compose.AlertDialog instead
- separate view model of RaceAndClassComposeFragment and AbilityScoresComposeFragment
- move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit
- set up funnels to track use of character creator



# ToDos
- fix quick wins of code inspection (unused resources, Kotlin findings)
- should the next button only enabled if next is possible?
- should character creation possible on each screen of character creator?
- should the next and previous label with "next" and "previous" or according to the screens they navigate to?
- use onNavigateToNext and onNavigateToPrvious in all *Screens
- extract bottomBar of *Screen in separate class
- move gender and race from RaceAndClassScreen to RaceScreen
- rename RaceAndClassScreen/Fragment to ClassScreen/Fragment
- add previous button to RaceAndClassComposeFragment
- display icons for classes and races in Character Creator
  - get dummy icons for tests
  - buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))



# Know-How



# Ideas
