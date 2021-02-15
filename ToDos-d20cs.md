# feature/DnD5e
## Requirements
+ Remove one method GameSystemType.getName() or RuleService().getName()
- update Gradle Plugin
- DnD5e
- configure Android Studio errors and warnings to 0
- automate steps in update test




## ToDos
- books of DnD5e should be only part of framework and not copied to d20cs
  - => load books from framework (classpath) in d20cs
  - => create DatabaseCreator.create() for DnD35/Pathfinder and DnD5e using different inputs for createScripts (String[] or int[])
    - create branch bug/dead_end
    - rollback to solution with String[] only
      - fix names of dndv35 scripts
      - check if its running or not
    - open DBHelper for diffrent script resources
      - interface ScriptResource { load(context: Context) : InputStream }
        - ClasspathScriptResource
        - RawScriptResource
      - GameSystemType
        - List<ScriptResource> createScripts
      - remove private static classes in GameSystemType
      - replaye GameSystemType enum with normal class

  - remove scripts loaded form framework
    - create_database.sql
    - dnd5e_phb_data.sql
    - dnd5e_phb_character.sql ???
     - characters differ in framework and d20cs, because framework contains more characters for testing



# feature/firebase_event_for_roll_standard_method
## Requirements



## ToDos
- release



# Know-How
- https://developer.android.com/kotlin/ktx/extensions-list List of KTX extensions
- https://developer.android.com/jetpack/compose
- https://developer.android.com/courses/pathways/compose



# Ideas
- SheetPageFragment
  - display number of hit dice
  - display saves next to attributes
  - add Appearance-, Money- and AbilitiesPanel to SheetPageFragment
- use jetpack compose
  - fragments of character creator
  - CombatPanel, CombatEditPanel, SavePanel
