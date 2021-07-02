# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")


# ToDos
- move getStarterPack from CharacterCreatorService to CharacterClassService
  - convert CharacterClassService from Java to Kotlin
- add StarterPack as property to CharacterClass entity
- implement Dao to load starter pack with one SelectionBox with one SelectionOption with one ItemGroup
- define way how to store starter packs (data tables)
  - define categories of equipment in starter packs
  - starter packs contain selections of item groups of categories weapon, armor and equipment pack
  - some selections contain default values
  - some selections contain groups of specific items like all martial melee weapons or all simple weapons
- implement equipment packs
  - equipment packs contain item groups
  - SelectionOption as interface
    - ItemSelectionOption contains ItemGroups
    - PackSelectionOption contains EquipmentPack
- implement creation of equipment (ItemGroups) for new character in CharacterCreatorService.createCharacter/addEquipment
- store equipment packs (https://open5e.com/sections/equipment-packs)
- add starter and equipment packs to database schema (create_database.sql)
- add starter and equipment packs to all game systems (sql)
  - DnD5e
    + Barbarian
    + Bard
    + Cleric
    - Druid
    - Fighter
    - Monk
    - Paladin
    - Ranger
    - Rogue
    - Sorcerer
    - Warlock
    - Wizard
  - DnDv35
  - Pathfinder
- update existing database with update scripts
  - DnD5e
  - DnDv35
  - Pathfinder



# Kow-How



# Ideas
