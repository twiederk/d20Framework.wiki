# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
- implement equipment screen
  - implement StarterPackBoxCard
    - reuse StringDropdownMenu from ClassScreen?
    - display proper current selection (replace "Text.name" with proper current selection)
    - use viewModel (expand CharacterCreatorViewModel)
- add List<StarterPackBoxCard> to viewModel
  - use "remember by" instead of "remember =" to get type automatically converted instead of using ".value"
  - use private _name as MutableState and wrap it with public name as LiveData. Then use name.observeAsState in composable to observe name. Change _name to change the value
- use LazyColumn for RaceList and StarterBoxList
//    LazyColumn(modifier = modifier) {
//        items(items = raceList) { race ->
//            RaceCard(assetId = R.drawable.race_dwarf, race = race)
//            Divider(color = Color.Black)
//        }
//    }
- test onCreateCharacter on each screen of character creator


# Know-How



# Ideas
- decide which feature to implement next

| Feature       | Character Creator    | DnD5e |
| ------------- |:--------------------:|:-----:|
| class images  | *                    |       |
| attack        |                      | *     |
| saves         |                      | *     |

- remove one deprecation warning per release
- Testing in Jetpack Compose Codelab (https://developer.android.com/codelabs/jetpack-compose-testing)
- Navigation in Jetpack Compose Codelab (https://developer.android.com/codelabs/jetpack-compose-navigation)
