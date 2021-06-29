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
- start first implementation based on definition below
- define way how to store starter packs (data tables)
  - define categories of equipment in starter packs
  - starter packs contain selections of item groups of categories weapon, armor and equipment pack
  - some selections contain default values
  - some selections contain groups of specific items like all martial melee weapons or all simple weapons
  - how to implement two items like
    - cleric:  (a) a light crossbow and 20 bolts or (b) any simple weapon
    - fighter: (a) a martial weapon and a shield or (b) two martial weapons
  - does a selection require a name?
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
