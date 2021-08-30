# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
* perform update test manually
* test: create character with DnDv35, switch game system to DnD5e, check if data of DnD5e is displayed in CharacterCreator
* framework DoD
* framework release
* DoD
* release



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
- replace magic number for id -1 with UNSAVED_ID = -1
* add compose asserts to RaceScreen display test using
  * composeTestRule.onRoot().printToLog("currentLabelExists") and
  * composeTestRule.onRoot(useUnmergedTree = true).printToLog("currentLabelExists")
- add default selection option for starter pack boxes

