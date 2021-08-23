# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")


# ToDos
- add starter packs to DnDv35 and Pathfinder
  - Pathfinder
    - activate all starter pack tests class by class
  - copy updated sql scripts from framework to app
- rename barbarian to proper class in DnD5e-, DnDv35- and PathfinderStarterPackTest
- decide if only base classes should be part of the first release
- add equipment packs to DnD5e, DnDv35 and Pathfinder
  - add PathfinderEquipmentTest.allEquipmentPacks
- update existing database with update scripts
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
