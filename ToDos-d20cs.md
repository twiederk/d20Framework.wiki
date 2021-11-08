# Requirements
## Business
* add class selection screen with images to character creator
* make GitHub repo CharacterSheetAndroidClient public
  * move wiki content from d20Framework repo to d20cs repo




## Technical
* update dependencies
  * update koinVersion = '3.1.3'
* remove one deprecation warning per release
* extend CharacterCreateActivity from ComposeActivity
* rename CharacterCreateActivity to CharacterCreatorActivity
* use `by` instead of `=` in `RaceScreenViewModel`, `ClassScreenViewModel `and `EquipmentScreenViewModel`
* CharacterCreator should use domain objects not view models
* move createCharacter from AbstractCharacterCreatorComposeFragment to CharacterCreatorViewModel: (activity) -> Unit


# ToDos
* DoR
* update dependencies
* choose deprecation warning to fix



# Know-How
* [Compose and other libraries](https://developer.android.com/jetpack/compose/libraries)
* [Back up user data with Auto Backup  |  Android Developers](https://developer.android.com/guide/topics/data/autobackup?hl=sl)
* [Android Espresso Tutorial - Testing Fragment in Isolation](https://youtu.be/4kYiSd2QsRE)
* [Easy Instrumented Tests (UI Tests) for Android in 2021](https://proandroiddev.com/easy-instrumented-tests-ui-tests-for-android-in-2021-2e28134ff309)


# Ideas


