# Requirements
+ analyse use of ARG
+ analyse character creator of DnDv35, Pathfinder and other apps
+ develop mockup for own [character creation](files/CharacterCreator.pdf "Mockup of Character Creator")
- implement ability scores fragment using MAD Skills - Navigation



# ToDos
- ask Mike and Simone for help (review)
  - print mockup (5th edtion and d20cs)
- implement ability scores fragment
  - create ability scores fragment
    - implement GUI
      - assign TextViews to baseline of EditTexts
      - complete AbilityScoresFragmentEspressoTest.fillAbilityScores_readDataFromCharacterData_displayProperAbilitySores()
    - implement updateCharacterData
    - improve test of character creation on AbilityScoresFragment with typed in ability scores (10, 11, 12, 13, 14, 15)
    - implement rolling of ability scores with standard method (4d6)
      - implement standard method in framework (4d6)
  - check handling of back button in character creator
    - What happends if back buttoon is pressed on RaceAndClassFragment?
    - https://developer.android.com/guide/navigation/navigation-principles
    - https://developer.android.com/guide/navigation/navigation-custom-back
    - https://stackoverflow.com/questions/51043428/handling-back-button-in-android-navigation-component
- add firebase events to each fragment and to CharacterCreateActivity
- configure funnels to track user activity



# Ideas
- configure IntelliJ errors and warnings to 0
- use properties to set version used by more than one dependency
  -  def nav_version = "2.3.2"; implementation "androidx.navigation:navigation-fragment:$nav_version"
- move *.doc files from d20cs to wiki
- create attack based on equipment selected in character creation
- use Funnels to track user activity before uninstalling the app
- fix database link in d20cs.mdb
- does the MessageManager constructor need a reference to context?

      
    
