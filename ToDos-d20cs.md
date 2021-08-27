# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
- fix instrumented tests
- add test AbilityScoresScreen.createCharacter
- add test EquipmentScreen.createCharacter
- add Test EquipmentScreen display list of starter packs
- add Test EquipmentScreen display message for empty list of starter packs
- display message for classes without starter pack
- test onCreateCharacter on each screen of character creator manually
- add tracking
 - display of equipment screen
 - selection of starter box equipment option
- perform update test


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
- DSL for setting up gameSystem and character
- use LazyColumn for RaceList and StarterBoxList
//    LazyColumn(modifier = modifier) {
//        items(items = raceList) { race ->
//            RaceCard(assetId = R.drawable.race_dwarf, race = race)
//            Divider(color = Color.Black)
//        }
//    }