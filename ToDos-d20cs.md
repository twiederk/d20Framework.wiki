# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
- implement creation of equipment (ItemGroups) for new character in CharacterCreatorService.createCharacter/addEquipment
  - fix: CharacterCreatorRobotronicTest.createCharacter_everythingIsFine_createCharacterEventIsLoggedInFirebase
    - reduce arrange block, maybe characterCreatorViewModel can be mocked
  - implement: CharacterCreatorEquipmentTest.fillEquipment_oneWeapon_oneItemGroupWithWeapon
    - replace val itemGroups in inteface StarterPackBoxOption with fun getItemGroups
- send email to Mike to ask for help for starter packs for pathfinder
- use LazyColumn for RaceList and StarterBoxList
//    LazyColumn(modifier = modifier) {
//        items(items = raceList) { race ->
//            RaceCard(assetId = R.drawable.race_dwarf, race = race)
//            Divider(color = Color.Black)
//        }
//    }
- test onCreateCharacter on each screen of character creator
- add tracking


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
