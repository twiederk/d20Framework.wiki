# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")


# ToDos
- add starter packs to DnD5e, DnDv35 and Pathfinder
  - DnD5e
    - offer more options for arcane focus for sorcerer, wizard and warlock
    - offer more options for holy symbol for cleric and paladin
    - offer more options for druidic focus for druid
    - check if simple, melee weapons are selected properly (druid for example)
    - copy dnd5e_data_phb.sql to d20cs
    - add new data to dnd5e_update*.sql script
  - DnDv35
    + Fighter
  - Pathfinder
  - copy updated sql scripts from framework to app
- add equipment packs to DnD5e, DnDv35 and Pathfinder
  - add PathfinderEquipmentTest.allEquipmentPacks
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
- add default selection option for starter pack boxes
