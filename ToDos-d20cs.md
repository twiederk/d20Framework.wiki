# feature/DnD5e
## Requirements
- DnD5e
+ Remove one method GameSystemType.getName() or RuleService().getName()




## ToDos
- sheet fragment
  - display proficiency bonus
    - hide proficiency bonus for other systems than DnD5e
      - move duplicated code to abstract class
      - abstract class should offer convenience methods: setText, hide/show
      - hide whole row in combat panel
      - check display of even and add rows
    - add SheetPanelFactory to Koin context
    - hide BAB, CMB/Grapple, CMD for DnD5e
    - extract content of page_sheet_combat.xml to separate xml file and include it in different layouts for w800
    - display proficiency bonus with plus sign
    - add Espresso tests for proficiency bonus
    - add unit tests for CombatPanel
    - replace TableLayout with ConstraintLayout
  - remove saves
  - display saves next to attributes
  - display number of hit dice




# feature/firebase_event_for_roll_standard_method
## Requirements
+ use ktx-libs
+ add firebase event if attribute values are rolled
+ fix GitHub access
- configure Android Studio errors and warnings to 0
- automate steps in update test



## ToDos



# Know-How
- https://developer.android.com/kotlin/ktx/extensions-list List of KTX extensions
- https://developer.android.com/jetpack/compose
- https://developer.android.com/courses/pathways/compose



# Ideas
