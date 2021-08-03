# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")


# ToDos
- implement creation of equipment (ItemGroups) for new character in CharacterCreatorService.createCharacter/addEquipment
- define way how to store starter packs (data tables)
  - some selections contain default values
- update mockup in Balsamique
- delete tabs starter_pack and starter_pack_old from DnD5e.xlsx
- add starter and equipment packs to all game systems (sql)
  - DnD5e
    - Barbarian
    - Bard
    - Cleric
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
    + Fighter
  - Pathfinder
- update existing database with update scripts
  - create_database.sql
    - CREATE TABLE class_starter_pack_box ...
    - CREATE TABLE class_starter_pack_box_option ...
    - CREATE TABLE equipment_pack
    - CREATE TABLE equipment_pack_item_group
  - dndv35_phb_data.sql
    - INSERT INTO class_starter_pack_box VALUES ...
    - INSERT INTO class_starter_pack_box_option VALUES ...
    - INSERT INTO equipment_pack VALUES ...
    - INSERT INTO equipment_pack_item_group VALUES ...
  - DnD5e
  - DnDv35
  - Pathfinder



# Kow-How



# Ideas
