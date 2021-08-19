# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
- check if create_database.sql is the same as in framework and contains all new DDL statements
- create update sql scripts with new DDL statements for all game systems (DnD5e, DnDv35, Pathfinder)
- implement creation of equipment (ItemGroups) for new character in CharacterCreatorService.createCharacter/addEquipment
  - add tests for CharacterCreator and creation and storing of equipment
- send email to Mike to ask for help for starter packs for pathfinder
- test onCreateCharacter on each screen of character creator
- add tracking
 - display of equipment screen
 - selection of starter box equipment option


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
- use LazyColumn for RaceList and StarterBoxList
//    LazyColumn(modifier = modifier) {
//        items(items = raceList) { race ->
//            RaceCard(assetId = R.drawable.race_dwarf, race = race)
//            Divider(color = Color.Black)
//        }
//    }