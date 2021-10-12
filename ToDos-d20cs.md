# Requirements
## Business
* create weapon attacks from character creator
* [DONE] Bug fix: race images of DnD5e



## Technical
* use Compose Navigation
  * remove nav-graph.xml
  * remove Fragments
* [DONE] update dependencies
* [DONE] remove one deprecated warning
  * update target version



# ToDos
* add weapon attack tests for
  * two handed weapon
  * range weapon
* maybe StarterKitViewModel should offer methods to return weapons, armor and goods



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


# Ideas
* Next versions
|Feature      | DnD5e | Character Creator  |
|-------------|-------|-------------------|
| class images  | - | * |
| saving throws | * | - |
| skills tab    | * | - |
| spells tabs   | * | - |
* display image in background of character list (CharacterListActivity)
