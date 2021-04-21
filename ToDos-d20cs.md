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
  - Alfred Sisley - https://developer.android.com/codelabs/jetpack-compose-layouts?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fcompose%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fjetpack-compose-layouts#2
  - get dummy icons for tests
    Image(
        painter = painterResource(id = assetId),
        modifier = modifier,
        contentDescription = null
    )
- buy content (icons) for RPG (check Marketplaces (Unity, Unreal, Godot))
- can fragments replaces by @Composable screens?



# Know-How



# Ideas
