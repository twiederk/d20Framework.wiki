# Requirements
## Business



## Technical



# ToDos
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
- set up funnels to track use of character creator
