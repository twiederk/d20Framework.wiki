# Requirements
+ add test with real SQLite database of latest version (getAllCharacters)
+ add test to check SqlCharacterDao.deleteSpellFromSpelllist()
+ move DoD and DoR to Wiki
+ structure resources directory (image, sql, db)
- Pathfinder: add races of Advanced Race Guide
- move content from Ideas_CharacterSheetAndroidClient.txt to backlog (E:\projects\DnDFramework\Projektmanagement\d20Framework_Backlog.docx)



# ToDos
- update existing app database with ARG data
- store tab/table and columns explainations
- use com.d20charactersheet:framework:3.3.0 in d20cs gradle.build dependencies
- DoD
- release
- requirements for d20cs
  - prepare survey
    - ask Mike for help
    - ask for game system
    - ask for additional content
    - ask for additional features
    - add free text field
  - add survey to release notes and about dialog



# Ideas
- add test DBHelper.createDatabase to check executed sql scripts for each game system. Extract Database Access from DBHelper to be able to mock execution of scripts.
- DBHelper is prepared to load sql scripts with given name (String) from classpath (d20framework), but Android has problems with executing long sql scripts. It is necessary to devide the existing sql scripts in smaller once. Suggestion: create a new directory structure, based on books belonging to a game system. <gamesystem> / <book>. Example: sqls/pathfinder/advanced_player_book