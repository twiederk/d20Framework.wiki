# Requirements
+ analyse use of ARG
+ analyse character creator of DnDv35, Pathfinder and other apps
+ develop mockup for own [character creation](files/CharacterCreator.pdf "Mockup of Character Creator")
- implement ability scores fragment using MAD Skills - Navigation



# ToDos
- add firebase events to each fragment and to CharacterCreateActivity
  - add events to onResume of fragments
       private val firebaseAnalytics: FirebaseAnalytics by inject()


    override fun onResume() {
        super.onResume()
        val bundle = Bundle()
        bundle.putString(FirebaseAnalytics.Param.SCREEN_NAME, "race_and_class_fragment")
        bundle.putString(FirebaseAnalytics.Param.SCREEN_CLASS, "RaceAndClassFragment")
        firebaseAnalytics.logEvent(FirebaseAnalytics.Event.SCREEN_VIEW, bundle)
    }

  - document new events
- configure funnels to track user activity
- set color schema on laptop

# Know-How
  - https://developer.android.com/reference/android/widget/NumberPicker NumberPicker
  - https://medium.com/@sc71/android-numberpickers-3ef535c45487 Android NumberPickers

# Ideas
- configure IntelliJ errors and warnings to 0
- use properties to set version used by more than one dependency
  -  def nav_version = "2.3.2"; implementation "androidx.navigation:navigation-fragment:$nav_version"
- move *.doc files from d20cs to wiki
- use Funnels to track user activity before uninstalling the app
- fix database link in d20cs.mdb
- does the MessageManager constructor need a reference to context?
- Character Creator
  - AbilityScoresFragment
    - ``     Roll  Race  Score  Mod``
    - ``Str    18    +2     20   +5``
    - use NumberPicker for attribute values
    - display modifier
    - display attribute values including racial attribute bonus
    - display racial bonus as text
  - create attack based on equipment selected in character creation
- ask Holger Trapp and Zhacrie White to join the project
- ask Melanie to join the project after integration of DnD5e
- DnD5e Starter Set: What is the content? Buy?
      
    
