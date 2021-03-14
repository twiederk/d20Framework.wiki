## Requirements
+ contact Melanie
+ add screenshot of GameSystemSelector to app store
- add class abilities to DnD5e



## ToDos
- **send promo codes to Melanie**
- add class abilities to DnD5e
  + Barbarian
  + Bard
  + Cleric
  + Druid
  + Fighter
  + Monk
  + Paladin
  + Ranger
  - Rogue
  - Sorcerer
  - Warlock
  - Wizard
- add class abilities to Belvador and Serio



# Know-How
- Best practices for coroutines in Android (https://developer.android.com/kotlin/coroutines/coroutines-best-practices)
- Material Design (https://material.io/)
- Material Design Components Android (https://material.io/components?platform=android)
- Material Design Icons (https://material.io/resources/icons/?style=baseline)
- Material color tool (https://material.io/resources/color/#!/?view.left=0&view.right=0)
- Material The type system (https://material.io/design/typography/the-type-system.htm)

- Layouts in Compose (https://developer.android.com/jetpack/compose/layout)
- Compose and ViewModels - Codelab (https://developer.android.com/codelabs/jetpack-compose-state?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fcompose%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fjetpack-compose-state#3)
- Memory in Compose - Codelab (https://developer.android.com/codelabs/jetpack-compose-state?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fcompose%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fjetpack-compose-state#4)
- State hoisting is a pattern of moving state up to make a component stateless.
  - When applied to composables, this often means introducing two parameters to the composable.
    - value: T – the current value to display
    - onValueChange: (T) -> Unit – an event that requests the value to change, where T is the proposed new value
- When hoisting state, there are three rules to help you figure out where it should go
  - State should be hoisted to at least the lowest common parent of all composables that use the state (or read)
  - State should be hoisted to at least the highest level it may be changed (or modified)
  - If two states change in response to the same events they should be hoisted together
- MutableState is intended to be read by Compose.
  - If this ViewModel was also used by the View system, it would be better to continue using LiveData.
- For State<T> transformations to work, the state must be read from a State<T> object.
  - If you had defined currentEditorPosition as a regular Int (private var currentEditPosition = -1), compose would not be able to observe changes to it.
- State<T> is intended to be used by Compose.
  - Application state that's used outside of Compose should not use State<T> to hold the state.


- There is no "visibility" property in compose.
  - Since compose can dynamically change the composition, you do not need to set visibility gone. Instead, remove composables from the composition.






# Ideas
- get know-how about archetypes
  - check email from Mike
- buy DnD accessories
- convert Linda and Leon to DnD5e characters
- buy DnD5e rule books
- analyses used screens
  - how long screens are used
  - navigation between screen
  - firebase + analyse tool?
- add Jetpack Compose
  + do Jetpack Compose code lab
  + use Android Studio Canary
  + update Android Gradle Plugin
  - convert AbilityScoresFragment to Jetpack Compose
   - use Jetpack Compose in AbilityScoresComposeFragment
     - fix error by setting listener
