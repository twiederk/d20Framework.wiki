# Requirements
## Business
* [DONE] create weapon attacks for weapons
* [DONE] Bug fix: race images of DnD5e



## Technical
* use compose navigation
* [DONE] update dependencies
* [DONE] update target version 31 (Android 12)



# ToDos
* extract `ClassScreenViewModel` from `CharacterCreatorViewModel`
* rename `CharacterCreatorViewModel` to `AbilityScoresScreenViewModel`
* check view models of character creator only contain properties of MutableState
* add to Merksätze
  * view models should only contain MutableState variables
  * view models should only be used by composables
  * view models should only be injected in activities
  * @Preview must be possible
* ask Stefan
  * when to use val title by shareViewModel.title.value and when to provide it as argument (shareViewModel.title.value)
  * check lession when Stefan removes the preview
* use latest stable version of d20framework



# Know-How
* [Jetpack Navigation Compose Animation](https://google.github.io/accompanist/navigation-animation/)
* [To-Do App with Jetpack Compose MVVM - Android Development](https://github.com/stevdza-san/To-Do-Compose/blob/master/app/build.gradle)
* [w3 Schools - SQL Tutorial](https://www.w3schools.com/sql/)
* [stevdza-san / To-Do-Compose](https://github.com/stevdza-san/To-Do-Compose)
* [Navigation Basics in Jetpack Compose](https://youtu.be/glyqjzkc4fk)
* calculate armor class from character creator
* Live Temlates
  * `comp` to set up a @Composable function
  * `prev `to create a @Preview composable function
  * `paddp `to add a padding Modifier in dp
  * `weight `to add a weight Modifier
  * `W`, `WR`, `WC` to surround the current composable with a Box, Row, or Column container
* Kotlin Talks
  * https://www.youtube.com/watch?v=w0kfnydnFWI
  * https://www.youtube.com/watch?v=tYcqn48SMT8
  * https://www.youtube.com/watch?v=SIr7mcnVy98
  * https://www.youtube.com/watch?v=-lVVfxsRjcY



# Ideas
* CharacterCreator should use domain objects not view models
* try to narrow argument list of character creator screens
  * `RaceScreen`
  * `ClassScreen`
  * `AbilityScoresScreen`
  * `EquipmentScreen`
* Move Next Versions table and ReleasePlan.xls to wiki
* display image in background of character list (CharacterListActivity)
* add firebase analytics to character creator screens
* Bug: DnDv35 starter pack of fighter contains shield as weapon, instead it should be shield as armor
* make GitHub repo CharacterSheetAndroidClient public
  * move wiki content from d20Framework repo to repo

|Feature        | DnD5e | Creator | Sheet |Size |
|---------------|-------|---------|-------|-----|
| class images  | -     | *       | -     | S   |
| saving throws | *     | -       | -     | M   |
| skills tab    | *     | -       | -     | M   |
| spells tabs   | *     | -       | -     | L   |
| body tab      | -     | -       | *     | L   |
