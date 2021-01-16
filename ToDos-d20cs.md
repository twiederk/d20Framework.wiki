# Requirements
+ analyse use of ARG
+ analyse character creator of DnDv35, Pathfinder and other apps
+ develop mockup for own [character creation](files/CharacterCreator.pdf "Mockup of Character Creator")
- implement one additional fragment using MAD Skills - Navigation
+ Know-How  
  - Navigation Getting Started - https://developer.android.com/guide/navigation/navigation-getting-started
  - Sample Donut App - https://github.com/android/architecture-components-samples/tree/main/MADSkillsNavigationSample
  - Test your fragments (https://developer.android.com/guide/fragments/test)
  - MAD Skills - Navigation (https://www.youtube.com/watch?v=fiQiMy0HzsY&list=PLWz5rJ2EKKc9VpBMZUS9geQtc5RJ2RsUd)
  - Navigating navigation by Ian Lake (https://www.youtube.com/watch?v=09qjn706ITA&t=3s)
  - Single activity: Why, when, and how by Ian Lake (https://www.youtube.com/watch?v=2k8x8V77CrU&feature=youtu.be)
  - Fragments: Past, present, and future (Android Dev Summit '19) by Ian Lake (https://youtu.be/RS1IACnZLy4)
  - ViewModel Overview (https://developer.android.com/topic/libraries/architecture/viewmodel)
  - ViewModels : A Simple Example (https://medium.com/androiddevelopers/viewmodels-a-simple-example-ed5ac416317e)



# ToDos
- ask Mike and Simone for help (review)
  - print mockup (5th edtion and d20cs)
- analyse character creation in d20cs
- implement ability scores fragment
  - get CharacterCreatorEspressoTest.createCharacter_allFieldsFilledProperly_createNewCharacter() running
    1. get CharacterCreatorTest.createCharacter_everythingIsFine_createNewCharacter running
    2. read data from GUI elements in RaceAndClassFragment
    - content of fragment must be stored in character by navigating to another fragment and by pressing create
    - add CharacterCreator object to Koin context and use in all fragments and activity
  - fix import of launchFragmentInContainer
  - remove GUI components as instance variables from RaceAndClassFragment
  - check handling of back button in character creator
    - https://developer.android.com/guide/navigation/navigation-principles
    - https://developer.android.com/guide/navigation/navigation-custom-back
    - https://stackoverflow.com/questions/51043428/handling-back-button-in-android-navigation-component
  - create ability scores fragment
  - complete CharacterCreator.createCharacter() see out commented code in the file
  - arrange navigation and create buttons
    - prev and next button above create button sharing the space equally
    - create button always at bottom using the whole width
  - delete code copied from NavBasicActivity to d20cs
    - MainActivity, activity_main.xml, content_main.xml
    - rename action from first fragment to second fragment
  - convert CharacterCreateActivity to Kotlin
    - move extension function setToolbarSubtitle from RaceAndClassFragment to CreateCharacterActivity


- Know-How
  - see Q&A video



# Ideas
- use properties to set version used by more than one dependency
  -  def nav_version = "2.3.2"; implementation "androidx.navigation:navigation-fragment:$nav_version"
- move *.doc files from d20cs to wiki
- create attack based on equipment selected in character creation

      
    
