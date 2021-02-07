# feature/DnD5e
## Requirements
- DnD5e
+ Remove one method GameSystemType.getName() or RuleService().getName()




## ToDos
- sheet fragment
  - display proficiency bonus
    - hide proficiency bonus for other systems than DnD5e
      - hide whole row in combat panel
      - check display even and add rows
    - move duplicated code to abstract class
    - hide BAB, CMB/Grapple, CMD for DnD5e
    - extract content of page_sheet_combat.xml to separate xml file and include it in different layouts for w800
    - display proficiency bonus with plus sign
    - add Espresso tests for proficiency bonus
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



# Ideas
