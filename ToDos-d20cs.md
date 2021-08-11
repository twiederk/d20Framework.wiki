# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
- implement equipment screen
  - add options for equipment pack box
  - how to load start box of proper class?
- send email to Mike to ask for help for starter packs for pathfinder
- order options alphabetically
- remove magic items form options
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
